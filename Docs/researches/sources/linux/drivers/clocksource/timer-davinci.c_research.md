# Research: sources/linux/drivers/clocksource/timer-davinci.c

## Purpose
- Implements TI DaVinci timers as a one-shot clockevent on TIM12 and a free-running clocksource/sched_clock on TIM34, with a special da830 mode that can use TIM12 for both roles.
- Centralizes the hardware bring-up in a reusable `davinci_timer_register()` helper.

## Important APIs and Data Structures
- `struct davinci_clockevent` wraps the event device, base address, and optional compare-register offset for hardware with direct compare support.
- Global `davinci_clocksource` stores the `clocksource`, mapped base, and selected counter register offset for sched_clock reads.
- Key APIs are `request_mem_region()`, `ioremap()`, `request_irq()`, `clockevents_config_and_register()`, `clocksource_register_hz()`, and `sched_clock_register()`.

## Control Flow
- `of_davinci_timer_register()` converts the DT node into a `davinci_timer_cfg`, obtains the clock, and delegates to `davinci_timer_register()`.
- `davinci_timer_register()` enables the clock, reserves/maps the register block, resets both timers, allocates the event wrapper, chooses either compare-mode or standard reprogramming based on `cmp_off`, requests the event IRQ, and then registers the clocksource and sched_clock.
- In standard mode TIM34 is periodic/free-running and TIM12 is one-shot; in compare mode TIM12 itself provides both the monotonic count and event compare point while leaving TIM34 untouched.

## Dependencies
- Depends on OF resource parsing, Linux clock handling, memory-region ownership, sched_clock, and timer-specific definitions from `clocksource/timer-davinci.h`.
- Uses raw relaxed MMIO access and direct TCR/TGCR programming rather than the generic MMIO helper for the source path.

## Integration Points
- Bound through `TIMER_OF_DECLARE(davinci_timer, "ti,da830-timer", of_davinci_timer_register)`.
- Exposes one clocksource (`tim12` or `tim34` depending on mode) and one one-shot clockevent device named `tim12`.

## Risks
- The dual mode controlled by `cmp_off` changes which half of the timer block is safe to touch; misunderstanding that split can break DSP coexistence on da830-like systems.
- Global `davinci_clocksource` means only one timer block can back sched_clock and the clocksource at a time.
- Cleanup is manual and layered, so later changes must preserve ordering across region reservation, mapping, IRQ registration, and clock enable.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` hook for `ti,da830-timer`.
- Runtime errors explicitly cover missing register range, incomplete IRQ tables, memory-region conflicts, IRQ request failures, and clocksource registration failure.
- A correct boot should show the chosen source timer name and a registered one-shot clockevent on TIM12.
