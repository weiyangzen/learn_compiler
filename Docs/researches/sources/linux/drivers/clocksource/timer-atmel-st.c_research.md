# Research: sources/linux/drivers/clocksource/timer-atmel-st.c

## Purpose
- Implements the AT91 system timer block using the slow 32 kHz clock as both a clocksource and a periodic/one-shot clockevent source.
- Works around hardware quirks in the asynchronously updated CRTR register.

## Important APIs and Data Structures
- File-global state includes `last_crtr`, `irqmask`, a singleton `clkevt`, the system-timer `regmap_st`, and `timer_latch`.
- `read_CRTR()` is the critical double-read helper that filters non-monotonic CPU-visible updates.
- Important APIs are `syscon_node_to_regmap()`, `clockevents_config_and_register()`, `clocksource_register_hz()`, and shared IRQ request.

## Control Flow
- `atmel_st_timer_init()` gets the syscon regmap, disables and flushes all timer interrupts, parses the shared IRQ, enables the slow clock, computes the periodic latch, and sets the RTMR prescaler.
- It registers the clockevent first with both periodic and one-shot support and then registers the `32k_counter` clocksource.
- Runtime mode switches are handled by updating either `PIMR` for periodic mode or `RTAR` for one-shot mode, with `at91rm9200_timer_interrupt()` dispatching according to the active status bit.

## Dependencies
- Depends on syscon/regmap access to the ST block, shared IRQ support, OF clock/IRQ helpers, and the generic clocksource/clockevent core.
- Hardware definitions come from `linux/mfd/syscon/atmel-st.h`.

## Integration Points
- Bound through `TIMER_OF_DECLARE(atmel_st_timer, "atmel,at91rm9200-st", atmel_st_timer_init)`.
- Exposes a low-rated but stable `32k_counter` clocksource and a corresponding clockevent device named `at91_tick`.

## Risks
- One-shot events rely on absolute alarm programming, so the code requires a minimum delta of two slow-clock ticks to avoid missing the compare and waiting for wrap.
- The timer IRQ is shared, and the file warns that interrupts are only guaranteed disabled if this handler is registered first.
- The 20-bit clocksource width is small, so wrap frequency is high and correctness depends on the generic timekeeping math.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` hook.
- Runtime errors cover regmap acquisition, IRQ setup, slow-clock enable, and zero-rate conditions.
- The explicit double-read of CRTR and the `BUG_ON(delta < 2)` path are good indicators of the hardware quirks this driver must satisfy.
