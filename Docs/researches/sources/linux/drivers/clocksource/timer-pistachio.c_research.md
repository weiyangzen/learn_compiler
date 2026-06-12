# Research: sources/linux/drivers/clocksource/timer-pistachio.c

## Purpose
This driver exposes the Pistachio general-purpose timer block solely as a stable clocksource and sched_clock.

## Important APIs/Data Structures
`struct pistachio_clocksource` stores the base, a raw spinlock, and the embedded `clocksource`. Key APIs are `clocksource_register_hz()`, `sched_clock_register()`, `syscon_regmap_lookup_by_phandle()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`pistachio_clksrc_of_init()` maps the timer block, switches the peripheral mux to the fast counter clock through a syscon regmap, enables required clocks, masks interrupts on all timer channels, enables the timer block globally, and registers the clocksource/sched_clock. Reads take a raw spinlock to enforce the hardware-required overflow-then-counter read order.

## Dependencies
The file depends on OF MMIO, named clocks (`sys`, `fast`), syscon/regmap integration, and generic clocksource support.

## Integration Points
It binds to `"img,pistachio-gptimer"` and intentionally provides no clockevent implementation.

## Risks
The correctness of the counter read path depends on strict register ordering and locking because the counter snapshot is only refreshed after reading the overflow register. It also assumes syscon access to the peripheral control block is available and correct.

## Test/Build Signals
Signals include successful fast-clock selection through regmap, sched_clock registration at the fast clock rate, and stable monotonic reads from the clocksource.
