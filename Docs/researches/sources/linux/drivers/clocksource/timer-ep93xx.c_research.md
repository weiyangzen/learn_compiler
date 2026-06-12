# Research: sources/linux/drivers/clocksource/timer-ep93xx.c

## Purpose
- Uses EP93xx timer 4 as a 40-bit high-quality clocksource/sched_clock and timer 3 as a one-shot clockevent source.
- Exploits the hardware split between free-running timer 4 and interrupt-capable timer 3.

## Important APIs and Data Structures
- `struct ep93xx_tcu` is a minimal wrapper around the mapped timer base.
- `ep93xx_clocksource_read()` uses `lo_hi_readq()` on timer 4's latch-low/high pair and masks the result to 40 bits.
- `ep93xx_clockevent` is a singleton one-shot event device driven from timer 3.

## Control Flow
- `ep93xx_timer_of_init()` allocates and maps the register block, parses the IRQ, stores the singleton pointer, enables timer 4 high-byte capture, and registers the clocksource plus sched_clock.
- It then requests the timer 3 IRQ and registers the one-shot clockevent using the fixed 508469 Hz timer rate.
- Runtime event programming disables timer 3, writes the next interval to `TIMER3_LOAD`, and re-enables the channel; the IRQ handler clears the interrupt and dispatches the event.

## Dependencies
- Depends on OF mapping/IRQ helpers, `io-64-nonatomic-lo-hi.h` for 40-bit reads, sched_clock, and the generic clocksource/clockevent core.
- Uses fixed hardware frequencies defined in the file rather than deriving them from a clock provider.

## Integration Points
- Bound through `TIMER_OF_DECLARE(ep93xx_timer, "cirrus,ep9301-timer", ep93xx_timer_of_init)`.
- Exposes a custom-read clocksource named `timer4` and a one-shot clockevent device.

## Risks
- The call to `clocksource_mmio_init(NULL, ..., ep93xx_clocksource_read)` relies on the custom read callback ignoring the MMIO wrapper base pointer, which is an unusual but intentional pattern.
- The event device name is `timer1` even though the implementation uses timer 3, which can confuse diagnostics.
- Global singleton state assumes one timer controller instance for the machine.

## Test/Build Signals
- Build-time signal is the single `TIMER_OF_DECLARE()` path.
- Runtime errors cover mapping and IRQ parsing, while IRQ request failure is only logged.
- Successful boot should register a 40-bit sched_clock and a 40-bit clocksource, which is distinctive compared with most 32-bit timer drivers.
