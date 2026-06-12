# Research: sources/linux/kernel/trace/rv/monitors/sleep/sleep.h

## Purpose
Contains the generated C representation of the `sleep` automaton used by its runtime monitor. It defines states, events, optional environment variables, transition table, initial state, and final states.

## Important APIs/Data Structures
- `MONITOR_NAME` is `sleep`.
- State enum: S0, S1, S2, S3, S4, S5, S6, S7.
- Event enum: abort_sleep, block_on_rt_mutex, clock_nanosleep, epoll_wait, futex_lock_pi, futex_wait, kernel_thread, kthread_should_stop, nanosleep flags, rt, sleep, wakeup source atoms.
- Environment enum: none.
- `automaton_sleep` stores state names, event names, transition function, initial state, and final-state bitmap.

## Control Flow
- There are no active callbacks in this header; the DA/HA/LTL runtime includes it and consults its transition data for each event.
- An unexpected transition maps to `INVALID_STATE`, causing the runtime to report a model violation through RV tracing/reactors.
- For hybrid monitors, environment names and stored-environment limits are used by guard and invariant checks in the corresponding `.c` file.

## Dependencies
- Generated from RV specifications and consumed by `rv/da_monitor.h`, `rv/ha_monitor.h`, or `rv/ltl_monitor.h` depending on monitor type.
- Depends on compile-time constants such as `MAX_HA_ENV_LEN`, `RV_MAX_LTL_ATOM`, or `RV_MAX_BA_STATES` where present.

## Integration Points
- Included directly by `sleep.c` after the runtime type macros are defined.
- Trace events in `sleep_trace.h` use the string names that this automaton exposes through the monitor runtime.

## Risks
- Manual edits can desynchronize the generated transition table from the formal specification.
- State/event enum order is ABI-like within the generated runtime because the transition matrix indexes by those enum values.
- Final-state choices drive violation semantics and should be changed only with the original specification.

## Test/Build Signals
- Build signal is successful inclusion by the monitor runtime with all static assertions satisfied.
- Runtime signal is expected `sleep` transition traces and violations only on transitions mapped to `INVALID_STATE` or failed guards.
