# Research: sources/linux/include/linux/aio.h

## Purpose
This header declares kernel asynchronous I/O teardown and cancellation-function hooks, with no-op stubs when AIO is disabled.

## Important APIs/Data Structures
It forward declares `struct kioctx`, `struct kiocb`, and `struct mm_struct`, defines `kiocb_cancel_fn`, and declares `exit_aio()` plus `kiocb_set_cancel_fn()`.

## Control Flow
When AIO is enabled, mm teardown calls `exit_aio()` and request setup can install a cancellation callback on a kiocb. Disabled builds compile these operations away.

## Dependencies
It depends on UAPI AIO ABI definitions and `CONFIG_AIO`.

## Integration Points
Memory-management exit paths and filesystem/block AIO request code use these hooks.

## Risks
Cancellation callbacks must match kiocb lifetime and locking rules. Disabled stubs mean callers cannot rely on cancellation behavior unless AIO is configured.

## Test/Build Signals
Build enabled/disabled AIO configs. Runtime signals include AIO request cancellation and mm teardown cleanup.
