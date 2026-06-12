# Research: sources/linux/include/linux/latencytop.h

## Purpose
`latencytop.h` exposes scheduler-latency accounting hooks used when `CONFIG_LATENCYTOP` is enabled. It records latency backtraces and provides no-op stubs when disabled.

## Important APIs/Data Structures
`struct latency_record` stores a fixed-depth backtrace, occurrence count, total time, and max latency. `LT_SAVECOUNT` and `LT_BACKTRACEDEPTH` size latency storage. `latencytop_enabled` gates accounting. `account_scheduler_latency()` is the public inline entry point, while `__account_scheduler_latency()` and `clear_tsk_latency_tracing()` are implemented elsewhere when enabled.

## Control Flow
With `CONFIG_LATENCYTOP`, callers invoke `account_scheduler_latency()`, which checks `latencytop_enabled` with `unlikely()` and calls the real accounting function only when tracing is active. Without the config, both accounting and clear operations compile to no-ops.

## Dependencies
The header depends on compiler branch annotations and `struct task_struct`. Enabled builds depend on scheduler/task internals and latencytop storage implemented outside this file.

## Integration Points
Scheduler and blocking paths can include this header to report latency without carrying feature-specific ifdefs at call sites. User-visible latencytop data is maintained by the implementation side.

## Risks
Accounting must remain cheap when disabled. Backtrace collection can be sensitive to scheduler context and locking. Stub behavior means tests must cover both enabled and disabled configurations.

## Test/Build Signals
Build signals are `CONFIG_LATENCYTOP=y` and `CONFIG_LATENCYTOP=n`. Runtime signals include enabling latencytop, inducing scheduler latency, validating counts/max values, and ensuring disabled builds have no behavior or overhead beyond the inline branch/stub.
