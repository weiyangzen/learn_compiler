# Research: sources/linux/block/blk-wbt.h

## Purpose
`blk-wbt.h` is the public internal header for writeback throttling. It exposes the queue-level control helpers used by the rest of the block layer and hides the implementation behind config-gated stubs.

## Important APIs/data structures
- `wbt_init_enable_default(struct gendisk *disk)`: initialize and auto-enable WBT when defaults say it should be active.
- `wbt_disable_default(struct gendisk *disk)`: disable WBT only when it was enabled by default.
- `wbt_enable_default(struct gendisk *disk)`: request default enablement.
- `wbt_get_min_lat(struct request_queue *q)`: fetch current latency target in nanoseconds.
- `wbt_disabled(struct request_queue *q)`: predicate for whether WBT is absent or off.
- `wbt_set_lat(struct gendisk *disk, s64 val)`: set latency target, with `-1` meaning use the default target.

## Control flow
- Callers include the header and invoke the helpers without needing their own `#ifdef CONFIG_BLK_WBT` guards.
- With `CONFIG_BLK_WBT` enabled, the declarations resolve to the implementation in `blk-wbt.c`.
- Without that config, the header converts init/enable/disable helpers into empty inline functions. There are no disabled-mode stubs for the query/set functions because they are only declared when the feature exists.

## Dependencies
- `struct gendisk` and `struct request_queue` from the core block headers.
- `CONFIG_BLK_WBT` Kconfig symbol.

## Integration points
- Used by queue setup and runtime configuration code that wants to attach or manipulate WBT.
- Keeps callers decoupled from `rq_qos` internals and `struct rq_wb`.
- Serves as the stable handoff from generic block code, elevator code, or disk setup code into the WBT subsystem.

## Risks
- The asymmetric stub coverage matters: `wbt_init_enable_default()`, `wbt_disable_default()`, and `wbt_enable_default()` are safe to call unconditionally, but callers must still respect that `wbt_get_min_lat()`, `wbt_disabled()`, and `wbt_set_lat()` only exist in enabled builds.
- Because the header presents a very small surface, lifecycle mistakes are easy to hide until runtime; for example, a caller may repeatedly invoke enable/disable without understanding the default-vs-manual state machine implemented in `blk-wbt.c`.

## Test/build signals
- Build signal is explicit through `#ifdef CONFIG_BLK_WBT`.
- Successful integration is usually visible indirectly through sysfs/debugfs or WBT behavior rather than through this header alone.
