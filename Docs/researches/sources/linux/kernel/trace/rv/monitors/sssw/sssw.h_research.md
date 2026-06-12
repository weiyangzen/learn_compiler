# Research: sources/linux/kernel/trace/rv/monitors/sssw/sssw.h

## Purpose
Contains the generated C representation of the `sssw` automaton used by its runtime monitor. It defines states, events, optional environment variables, transition table, initial state, and final states.

## Important APIs/Data Structures
- `MONITOR_NAME` is `sssw`.
- State enum: runnable, signal_wakeup, sleepable, sleeping.
- Event enum: sched_set_state_runnable, sched_set_state_sleepable, sched_switch_blocking, sched_switch_in, sched_switch_preempt, sched_switch_suspend, sched_switch_yield, sched_wakeup, signal_deliver.
- Environment enum: none.
- `automaton_sssw` stores state names, event names, transition function, initial state, and final-state bitmap.

## Control Flow
- There are no active callbacks in this header; the DA/HA/LTL runtime includes it and consults its transition data for each event.
- An unexpected transition maps to `INVALID_STATE`, causing the runtime to report a model violation through RV tracing/reactors.
- For hybrid monitors, environment names and stored-environment limits are used by guard and invariant checks in the corresponding `.c` file.

## Dependencies
- Generated from RV specifications and consumed by `rv/da_monitor.h`, `rv/ha_monitor.h`, or `rv/ltl_monitor.h` depending on monitor type.
- Depends on compile-time constants such as `MAX_HA_ENV_LEN`, `RV_MAX_LTL_ATOM`, or `RV_MAX_BA_STATES` where present.

## Integration Points
- Included directly by `sssw.c` after the runtime type macros are defined.
- Trace events in `sssw_trace.h` use the string names that this automaton exposes through the monitor runtime.

## Risks
- Manual edits can desynchronize the generated transition table from the formal specification.
- State/event enum order is ABI-like within the generated runtime because the transition matrix indexes by those enum values.
- Final-state choices drive violation semantics and should be changed only with the original specification.

## Test/Build Signals
- Build signal is successful inclusion by the monitor runtime with all static assertions satisfied.
- Runtime signal is expected `sssw` transition traces and violations only on transitions mapped to `INVALID_STATE` or failed guards.
