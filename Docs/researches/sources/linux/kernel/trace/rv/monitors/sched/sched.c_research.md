# Research: sources/linux/kernel/trace/rv/monitors/sched/sched.c

## Purpose
Implements the runtime side of the `sched` runtime-verification container monitor; it groups scheduler specification monitors and lets tracefs enable or disable the collection as a container.

## Important APIs/Data Structures
- `rv_sched` is the exported container `struct rv_monitor`.
- `register_sched()` and `unregister_sched()` bind the container to the RV monitor registry.
- The description field is exposed through the per-monitor tracefs `desc` file.

## Control Flow
- Defines the global `rv_sched` container monitor and registers it during module init.
- The monitor has no event-processing callbacks; child monitors register beneath it and carry the actual verification logic.
- Module exit unregisters the container from the RV core.

## Dependencies
- `RV` and at least three per-task monitor slots via `RV_PER_TASK_MONITORS >= 3`
- `linux/rv.h` and child monitor registration through `rv_register_monitor()`

## Integration Points
- Registers with the RV core as a top-level monitor.
- Uses the generated `sched.h` automaton or LTL state code and the `sched_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- enabling a container can enable all immediate children, so child monitor costs and tracepoint availability matter
- nested monitor depth is intentionally limited by core RV registration

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `sched` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
