# Research: sources/linux/drivers/clocksource/timer-rockchip.c

## Purpose
This file supports Rockchip timer hardware by assigning one timer instance as the clockevent source and another as the clocksource/sched_clock source.

## Important APIs/Data Structures
`struct rk_timer` wraps MMIO, control register, clocks, IRQ, and rate; `struct rk_clkevt` embeds a `clock_event_device`. Registration uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`rk_timer_init()` uses first-call/second-call behavior: the first matching node becomes the clockevent timer through `rk_clkevt_init()`, and the second becomes the clocksource through `rk_clksrc_init()`. `rk_timer_probe()` is the common resource setup path, while the event callbacks program countdown reload registers and the interrupt handler disables the timer in oneshot mode before dispatching.

## Dependencies
The file depends on OF MMIO/IRQ parsing, named clocks (`pclk`, `timer`), and the generic timekeeping frameworks.

## Integration Points
It binds to `"rockchip,rk3288-timer"` and `"rockchip,rk3399-timer"`, with a different control-register offset for rk3399.

## Risks
The role split depends on node initialization order, not explicit DT properties, so multiple nodes must appear in the expected sequence. Both global role pointers are intentionally left non-NULL on failure to prevent repeated init attempts, which can hide retries.

## Test/Build Signals
Signals are successful clockevent registration on the first node, successful clocksource/sched_clock registration on the second, and correct control-register offset selection for rk3399.
