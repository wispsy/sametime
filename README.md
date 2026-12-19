<table>
  <tr>
    <td valign="middle">
      <img src="https://raw.githubusercontent.com/wispsy/sametime/main/docs/assets/sametime-avatar.png" width="75" alt="sametime mark" />
    </td>
    <td valign="middle">
      <h1>sametime</h1>
      <a href="https://github.com/wispsy/sametime/actions/workflows/ci.yml"><img src="https://img.shields.io/badge/CI%20%F0%9F%8D%91-private-blue" alt="CI 🍑 | private" /></a>
      <a href="https://pypi.org/project/sametime/"><img src="https://img.shields.io/pypi/v/sametime" alt="pypi | version" /></a>
      <a href="#quickstart"><img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="python | 3.14+" /></a>
    </td>
  </tr>
</table>

Bounded synchronous thread concurrency for independent I/O operations.

`sametime` provides structured thread management built directly on Python's standard library `concurrent.futures`. Requires Python 3.14+.

## Quickstart

```sh
python -m pip install sametime
```

### Basic Parallel Mapping

```python
from sametime import thread_map

results = thread_map(len, ['hello', 'world', 'concurrency'], max_workers=3)
assert results == [5, 5, 11]
```

### Streaming Results As They Complete

```python
from sametime import thread_iter

with thread_iter(fetch, urls, max_workers=4, ordered=False) as stream:
    for item in stream:
        handle(item)
```

### Tolerating Per-Item Errors with `Outcome`

```python
from sametime import thread_outcomes

with thread_outcomes(int, ['10', 'invalid', '30'], max_pending=2) as results:
    for outcome in results:
        if outcome.ok:
            print(f"Item #{outcome.index} = {outcome.value}")
        else:
            print(f"Item #{outcome.index} error: {outcome.error}")
```

## Highlights

- **Strict Resource Bounds**: Controls both worker count (`max_workers`) and queued futures (`max_pending`), preventing memory ballooning on large/infinite input iterables.
- **Context-Managed Lifecycle**: Automatic cancellation of pending tasks and graceful thread joins on context exit.
- **Ordered & Unordered Execution**: Preserve input order or stream results as soon as they complete (`ordered=False`).
- **Flexible Failure Strategies**: Choose between fail-fast behavior (`thread_map`, `thread_iter`) or indexed outcomes with error capture (`thread_outcomes`).
- **Consumer-Thread Callbacks**: `on_result` callbacks execute safely on the caller's thread before results are yielded.

## Documentation

See [docs/api.md](https://github.com/wispsy/sametime/blob/main/docs/api.md) for full API details, threading guarantees, and design considerations.

## Development

Use [Evok](https://pypi.org/project/evok/) and the [local verification commands](https://github.com/wispsy/sametime/blob/main/docs/manual-verification.md#local-verification).
The test suite uses standard-library unittest under Peaches; no runtime dependency is added.

## License

MIT
