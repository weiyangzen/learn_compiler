# Research: sources/linux/block/blk-timeout.c

## Purpose
`blk-timeout.c` provides generic request timeout support for the block layer. It manages queue timeout scheduling, request deadlines, manual abort triggering, and optional fault injection for timeout testing.

## Important APIs/data structures
- `blk_abort_request(struct request *req)`: forces a request into timeout handling by setting its deadline to `jiffies` and scheduling queue timeout work.
- `blk_rq_timeout(unsigned long timeout)`: clamps a timeout expiration to the block layer’s maximum future timeout window.
- `blk_add_timer(struct request *req)`: installs or tightens the queue timeout timer for a request being issued.
- `blk_timeout_mask`: late-initialized mask used by `blk_round_jiffies()` to round timer expirations roughly to the next second.
- Fault-injection pieces under `CONFIG_FAIL_IO_TIMEOUT`:
  - `fail_io_timeout` fault attribute
  - `__blk_should_fake_timeout()`
  - boot parameter parser `setup_fail_io_timeout()`
  - debugfs registration `fail_io_timeout_debugfs()`
  - sysfs-style show/store helpers `part_timeout_show()` and `part_timeout_store()`

## Control flow
- Initialization:
  - `blk_timeout_init()` runs as a `late_initcall` and computes `blk_timeout_mask` from `HZ`.
  - Under `CONFIG_FAIL_IO_TIMEOUT`, a separate late initcall publishes fault-injection controls in debugfs and the boot parameter parser handles `fail_io_timeout=`.
- When a request is issued, `blk_add_timer()`:
  - fills in `req->timeout` from `q->rq_timeout` if needed,
  - clears `RQF_TIMED_OUT`,
  - records the raw deadline in `req->deadline`,
  - rounds and clamps the queue timer expiration,
  - calls `mod_timer()` only if the timer is absent or materially later than the new request’s expiration.
- `blk_abort_request()` does not directly invoke low-level timeout recovery. Instead it updates `req->deadline` and schedules `q->timeout_work`, relying on the existing timeout scan path to observe the change.
- Fault injection integrates in two directions:
  - `__blk_should_fake_timeout()` lets other code ask whether a timeout should be simulated.
  - `part_timeout_show()/store()` expose the `QUEUE_FLAG_FAIL_IO` bit through a per-disk attribute.

## Dependencies
- Core block queue/request types from `linux/blkdev.h`.
- Queue timeout work and request state from `blk.h` and `blk-mq.h`.
- Fault injection infrastructure from `linux/fault-inject.h`.
- Kernel timers, jiffies, and initcall machinery.

## Integration points
- Request issue paths call `blk_add_timer()`.
- Timeout recovery paths consume `req->deadline` and `q->timeout`.
- LLDD timeout handlers are indirectly triggered by the normal timeout scan after `blk_abort_request()`.
- Fault injection hooks integrate with generic failure infrastructure, boot parameters, debugfs, and queue flags.
- `part_timeout_show()` / `part_timeout_store()` are declared in `blk.h` for use by the wider block sysfs attribute layer.

## Risks
- Timeout precision is deliberately approximate because expirations are rounded and grouped. Code that expects exact per-request deadlines would be wrong.
- `blk_abort_request()` relies on “no fancy synchronizations” and assumes the timeout scan will promptly see the updated deadline. That is suitable for recovery triggering, not for strict real-time guarantees.
- The fault-injection path can change observed timeout behavior independently of hardware, so diagnostics have to account for `CONFIG_FAIL_IO_TIMEOUT` and queue fail flags.

## Test/build signals
- `CONFIG_FAIL_IO_TIMEOUT` gates additional test hooks, boot-time parsing, debugfs state, and per-disk timeout-fail toggles.
- Exported symbol: `__blk_should_fake_timeout()` for test-aware callers.
- `late_initcall()` registrations are explicit lifecycle markers.
- Visible runtime signals include `QUEUE_FLAG_FAIL_IO`, debugfs `fail_io_timeout`, and the per-part timeout show/store helpers.
