# Research: sources/linux/drivers/clocksource/timer-goldfish.c

## Purpose
- Provides Goldfish emulator timer support as a 64-bit clocksource and a one-shot clockevent source.
- Treats the hardware timebase as nanosecond-scaled and uses absolute alarm programming.

## Important APIs and Data Structures
- `struct goldfish_timer` bundles the MMIO base, reserved I/O memory resource, `clocksource`, and `clock_event_device`.
- `goldfish_timer_read()` combines `TIMER_TIME_LOW` and `TIMER_TIME_HIGH` into a 64-bit tick value.
- Important APIs are `request_resource()`, `clocksource_register_hz()`, `request_irq()`, and `clockevents_config_and_register()`.

## Control Flow
- `goldfish_timer_init()` allocates the wrapper, fills the clockevent callbacks, reserves the MMIO resource, defines the clocksource, registers it at `NSEC_PER_SEC`, requests the IRQ, and registers the one-shot event device.
- Runtime one-shot setup first enables interrupts via `goldfish_timer_set_oneshot()`, then `goldfish_timer_next_event()` reads the current absolute time and writes a future alarm value.
- The IRQ handler clears the timer interrupt and dispatches the clockevent handler.

## Dependencies
- Depends on Goldfish MMIO helper accessors from `linux/goldfish.h` and timer register definitions from `clocksource/timer-goldfish.h`.
- Uses the generic clocksource/clockevent core but does not involve DT, sched_clock, or a platform driver in this file.

## Integration Points
- Exposes a callable `goldfish_timer_init(int irq, void __iomem *base)` helper for board or architecture code to invoke.
- Registers a clocksource and a one-shot clockevent device both named `goldfish_timer`.

## Risks
- The clocksource is registered with `.flags = 0` instead of `CLOCK_SOURCE_IS_CONTINUOUS`, which means generic selection behavior depends on other clocksource heuristics.
- There is no cleanup on later failures after resource reservation or clocksource registration, so partial bring-up can leak reservations.
- The assumed 1 GHz timebase (`NSEC_PER_SEC`) is correct only if the emulator preserves that contract.

## Test/Build Signals
- Build-time signal is the exported `__init` helper rather than a DT or module hook.
- Runtime diagnostics explicitly report resource allocation or IRQ registration failures.
- Correct emulator behavior should show a 64-bit clocksource and one-shot alarms that are programmed in absolute time rather than relative count mode.
