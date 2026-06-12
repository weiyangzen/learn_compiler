# Research: sources/linux/include/linux/clockchips.h

## Purpose
This header defines the clock event device abstraction used by the generic clockevents and tick subsystems to program timer interrupts.

## Important APIs/Data Structures
`enum clock_event_state` models detached, shutdown, periodic, oneshot, and stopped oneshot states. `struct clock_event_device` contains event programming callbacks, state transition callbacks, broadcast hooks, frequency conversion fields, feature flags, CPU affinity, rating, IRQ, and module owner. Helpers test state and compute scaled multipliers.

## Control Flow
A timer driver fills a `clock_event_device`, configures mult/shift and min/max deltas, then registers it with `clockevents_register_device()` or `clockevents_config_and_register()`. The clockevents core assigns `event_handler`, calls state transition callbacks, and uses `set_next_event()` or `set_next_ktime()` to program timer deadlines.

## Dependencies
The full interface is guarded by `CONFIG_GENERIC_CLOCKEVENTS`. It depends on `clocksource.h`, cpumasks, ktime, notifier infrastructure, and `enum clocksource_ids` for coupled clocksource mode.

## Integration Points
It integrates hardware timer drivers with generic tick, high-resolution timer, CPU-local timer, and broadcast-timer infrastructure.

## Risks
State fields should be read through accessors. Bad min/max delta or mult/shift values cause missed or early interrupts. Broadcast support is highly configuration-dependent, and per-CPU affinity must match hardware capabilities.

## Test/Build Signals
With `CONFIG_GENERIC_CLOCKEVENTS` disabled, suspend/resume and broadcast helpers become stubs. Runtime signals include registered clock event devices, successful oneshot/periodic transitions, working tick broadcast, and stable high-resolution timer behavior.
