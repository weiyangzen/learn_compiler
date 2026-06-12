# Research: sources/linux/kernel/trace/rv/monitors/rtapp/rtapp.c

## Purpose
Implements the runtime side of the `rtapp` runtime-verification container monitor; it groups monitors that detect real-time application behaviors likely to cause latency, such as page faults and undesirable sleeps.

## Important APIs/Data Structures
- `rv_rtapp` is the exported container `struct rv_monitor`.
- `register_rtapp()` and `unregister_rtapp()` bind the container to the RV monitor registry.
- The description field is exposed through the per-monitor tracefs `desc` file.

## Control Flow
- Defines the global `rv_rtapp` container monitor and registers it during module init.
- The monitor has no event-processing callbacks; child monitors register beneath it and carry the actual verification logic.
- Module exit unregisters the container from the RV core.

## Dependencies
- `RV` and at least two per-task monitor slots via `RV_PER_TASK_MONITORS >= 2`
- `linux/rv.h` and child monitor registration through `rv_register_monitor()`

## Integration Points
- Registers with the RV core as a top-level monitor.
- Uses the generated `rtapp.h` automaton or LTL state code and the `rtapp_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- container registration order matters because child monitors refer to `rv_rtapp`
- slot pressure can prevent multiple per-task children from being active together

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `rtapp` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
