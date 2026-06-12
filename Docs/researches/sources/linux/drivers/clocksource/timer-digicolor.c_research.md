# Research: sources/linux/drivers/clocksource/timer-digicolor.c

## Purpose
- Uses Conexant Digicolor timers with Timer B as the down-counting clocksource/sched_clock and Timer C as the clockevent source.
- Avoids Timer A because that channel is reserved for watchdog support.

## Important APIs and Data Structures
- `struct digicolor_timer` stores the MMIO base, precomputed `ticks_per_jiffy`, chosen timer ID, and embedded `clock_event_device`.
- `dc_timer_dev` is a single global instance preconfigured to use `TIMER_C` for events.
- Important APIs are `clocksource_mmio_init()`, `sched_clock_register()`, `request_irq()`, and direct byte/word MMIO accessors.

## Control Flow
- `digicolor_timer_init()` maps the shared timer/watchdog register block, parses the IRQ associated with Timer C, enables the timer clock, and computes the per-jiffy reload count.
- It disables and reloads Timer B as a free-running counter, registers the down-counting clocksource and sched_clock, then requests the Timer C IRQ and registers periodic/one-shot clockevent operations.
- Runtime event operations simply disable, load, and re-enable Timer C in periodic or one-shot mode.

## Dependencies
- Depends on OF address/IRQ/clock helpers, sched_clock, and the generic MMIO clocksource helper.
- Relies on a shared register block that is intentionally not requested exclusively because it overlaps the watchdog timer.

## Integration Points
- Bound through `TIMER_OF_DECLARE(conexant_digicolor, "cnxt,cx92755-timer", digicolor_timer_init)`.
- Exposes a clocksource named after the DT node and a clockevent device named `digicolor_tick`.

## Risks
- Shared ownership with the watchdog block means external register users can interfere if platform code is not disciplined.
- The driver uses global singleton state and `cpu_possible_mask` for the clockevent even though the event timer is not per-CPU hardware.
- Timer role assignment is fixed to B and C, so other firmware or drivers must stay away from those channels.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` hook.
- Runtime errors cover mapping, IRQ parsing, clock lookup, and IRQ request failures.
- Successful bring-up should show both a down-counting MMIO clocksource and a registered Timer C interrupt handler.
