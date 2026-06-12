# Research: sources/linux/drivers/clocksource/timer-fsl-ftm.c

## Purpose
- Implements Freescale FlexTimer hardware as a 16-bit clocksource and a paired periodic/one-shot clockevent source using two timer instances.
- Selects a prescaler dynamically so the periodic event interval fits in the 16-bit hardware counter.

## Important APIs and Data Structures
- `struct ftm_clock_device` stores the source/event MMIO bases, periodic cycle count, chosen prescaler exponent, and endianness flag.
- Global `priv` is the singleton state used by both source and event paths and by the sched_clock reader.
- Important helpers are `ftm_counter_enable()`, `ftm_set_next_event()`, `ftm_clocksource_init()`, `ftm_clockevent_init()`, and `ftm_calc_closest_round_cyc()`.

## Control Flow
- `ftm_timer_init()` allocates the singleton, maps separate source and event register banks, parses the IRQ, discovers whether the device is big-endian, enables the named clocks, computes a suitable prescaler, and then initializes the clocksource followed by the clockevent.
- The clocksource path resets the counter, registers sched_clock, registers a 16-bit up-counting MMIO clocksource, and then enables the counter.
- The event path resets the event counter, requests the IRQ, registers periodic and one-shot clockevent callbacks, and enables the event counter.

## Dependencies
- Depends on OF mapping/IRQ helpers, a specific set of named clocks (`ftm-evt-counter-en`, `ftm-evt`, `ftm-src-counter-en`, `ftm-src`), sched_clock, and the generic MMIO clocksource helper.
- Register layout and bit definitions come from `linux/fsl/ftm.h`.

## Integration Points
- Bound through `TIMER_OF_DECLARE(flextimer, "fsl,ftm-timer", ftm_timer_init)`.
- Exposes a clocksource named `fsl-ftm`, a sched_clock reader, and a periodic/one-shot clockevent device named `Freescale ftm timer`.

## Risks
- Global singleton state means only one FTM pair can back timekeeping.
- The clocksource is only 16-bit, so the chosen registered frequency directly affects wrap safety.
- The clock tree contract is strict; missing any of the expected named clocks prevents bring-up.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` early-init path.
- Runtime diagnostics report mapping failures, clock lookup/enable failures, prescaler overflow, and IRQ registration errors.
- Endianness is DT-driven, so validation on big-endian and little-endian variants is a meaningful compatibility signal.
