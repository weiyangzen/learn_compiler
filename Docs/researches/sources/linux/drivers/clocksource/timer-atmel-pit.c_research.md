# Research: sources/linux/drivers/clocksource/timer-atmel-pit.c

## Purpose
- Uses the AT91 PIT as both a clocksource and a periodic clockevent source.
- Builds a wider effective clocksource by combining the PIT image/count registers with software-maintained elapsed state.

## Important APIs and Data Structures
- `struct pit_data` owns the MMIO base, clock handle, IRQ, software-extended counter state, and embedded `clocksource` and `clock_event_device`.
- `read_pit_clk()` is the key source-side routine, combining `PIIR` interval count plus current interval progress with the software `cnt`.
- Important APIs are `clocksource_register_hz()`, `request_irq()`, and `clockevents_register_device()`.

## Control Flow
- `at91sam926x_pit_dt_init()` maps the PIT registers, enables `mck`, parses the IRQ, derives the PIT tick rate as `mck / 16`, computes the per-jiffy cycle count, and resets the hardware.
- It registers the clocksource first, then requests the shared IRQ, and finally registers a periodic-only clockevent device.
- The IRQ handler acknowledges delayed PIT interrupts by reading `PIVR`, updates the software-extended count, and invokes the clockevent handler only when the device is in periodic mode.

## Dependencies
- Depends on OF address/IRQ/clock helpers, shared IRQ handling, and the generic clocksource/clockevent core.
- Uses only relaxed MMIO accessors and local IRQ disabling around the composite clocksource read path.

## Integration Points
- Bound through `TIMER_OF_DECLARE(at91sam926x_pit, "atmel,at91sam9260-pit", at91sam926x_pit_dt_init)`.
- Registers both a `clocksource` named `pit` and a periodic `clock_event_device` with the same logical hardware block.

## Risks
- The effective clocksource width depends on periodic interrupt servicing updating `cnt`, so the quality of the source is coupled to the event path.
- One-shot mode is not implemented; only periodic events are exposed.
- Cleanup is limited on failure paths after partial registration, which is common in early init code.

## Test/Build Signals
- Build-time signal is the single `TIMER_OF_DECLARE()` early-init path.
- Runtime logs cover mapping, clock acquisition, clock enable, IRQ parsing, and IRQ request failures.
- The clocksource mask is derived from `cycle` size and 12 PICNT bits, which is a useful sanity point when validating unusual clock rates.
