# Research: sources/linux/drivers/clocksource/timer-zevio.c

## Purpose
This driver configures one Zevio timer channel as a oneshot clockevent and a second channel as a free-running 16-bit clocksource.

## Important APIs/Data Structures
- `struct zevio_timer` owns the shared base, timer1/timer2 sub-bases, interrupt register block, clock handle, clockevent device, and generated names.
- `zevio_timer_set_event()`, `zevio_timer_shutdown()`, and `zevio_timer_set_oneshot()` control timer1.
- `zevio_timer_interrupt()` acknowledges the match interrupt, stops timer1, and calls the event handler.
- `clocksource_mmio_init()` is used on timer2 with `clocksource_mmio_readw_up`.

## Control Flow
- `zevio_timer_add()` allocates state, maps the timer and interrupt resources, fetches the clock, synthesizes instance-specific names from the physical address and node name, and optionally sets up clockevent support if an IRQ block is present.
- Timer1 is configured to count down to match zero for oneshot events.
- Timer2 is reset, started in incrementing forever mode, and registered as a continuous clocksource.
- `zevio_timer_init()` is just a thin wrapper around `zevio_timer_add()`.

## Dependencies
- OF mapping/address/IRQ helpers, common clock framework, Linux clockevents/clocksource MMIO helpers, and slab allocation.
- Bound early through `TIMER_OF_DECLARE(zevio_timer, "lsi,zevio-timer", ...)`.

## Integration Points
- Clock rate comes from the DT clock provider via `clk_get_rate(timer->clk)`.
- Clockevent is optional at runtime; if the interrupt block or IRQ is missing, the file still registers the clocksource path.

## Risks
- `request_irq()` failure only logs an error; the code still proceeds to `clockevents_config_and_register()`, leaving a partially initialized clockevent.
- The clocksource is only 16-bit, which implies frequent wraparound and increases dependence on the generic clocksource framework's wrap handling.
- Resource cleanup is limited on failure paths after partial init.

## Test/Build Signals
- Early registration through `TIMER_OF_DECLARE`.
- Success paths emit `Added ... as clockevent` and `Added ... as clocksource`, which are the main runtime confirmation points.
