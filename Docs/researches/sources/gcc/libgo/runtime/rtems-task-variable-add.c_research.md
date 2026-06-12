# Research: sources/gcc/libgo/runtime/rtems-task-variable-add.c

## Purpose
This file provides an RTEMS-specific replacement for GNU TLS registration. Because RTEMS does not support `__thread`, libgo uses RTEMS task variables to associate per-task state.

## Important APIs/data structures
- `__wrap_rtems_task_variable_add(void **var)`: wrapper around `rtems_task_variable_add`.
- RTEMS types `rtems_status_code`, `RTEMS_SELF`, and `RTEMS_SUCCESSFUL`.

## Control flow
The wrapper registers `var` as a task-specific variable for the current RTEMS task. If registration fails, it reports the RTEMS error with `rtems_error` and then trips `__go_assert(0)` to stop execution.

## Dependencies
- RTEMS headers `rtems/error.h`, `rtems/system.h`, `rtems/rtems/tasks.h`.
- `go-assert.h` for fatal assertion behavior.

## Integration points
- Used only on RTEMS builds to emulate thread-local runtime storage expected elsewhere in libgo.
- Fits alongside the TLS assumptions in `proc.c`/`runtime.h`.

## Risks
- No fallback path exists; failure to install the task variable is immediately fatal.
- This wrapper is RTEMS-specific infrastructure, so it may receive less routine cross-platform testing.

## Test/build signals
- Only relevant for RTEMS targets.
- The `__wrap_` naming suggests link-time wrapping/injection into the RTEMS-facing TLS setup path.
