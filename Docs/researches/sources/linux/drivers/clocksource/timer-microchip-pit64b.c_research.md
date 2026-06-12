# Research: sources/linux/drivers/clocksource/timer-microchip-pit64b.c

## Purpose
This file drives the Microchip 64-bit PIT block as a split-role timer source, using one registration pass for a clockevent instance and a second pass for a clocksource/sched_clock/delay instance.

## Important APIs/Data Structures
`struct mchp_pit64b_timer` stores base and clock selection mode, while wrapper structs `mchp_pit64b_clkevt` and `mchp_pit64b_clksrc` embed the framework devices. Important APIs include `clocksource_register_hz()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`mchp_pit64b_dt_init()` counts how many matching nodes have been seen and uses the first for clockevent setup and the second for clocksource setup. Each path chooses a clock source and prescaler in `mchp_pit64b_init_mode()`, initializes the hardware, and then registers the relevant framework device; suspend/resume are implemented for both roles.

## Dependencies
The driver depends on two clocks (`pclk`, `gclk`), OF MMIO/IRQ mapping, generic clocksource/clockevents, and optional ARM delay support.

## Integration Points
It binds to `"microchip,sam9x60-pit64b"` and expects multiple DT instances or repeated initialization opportunities so both roles can be registered.

## Risks
Correct timing depends on a nontrivial clock-selection algorithm with hardware constraints on `gclk` versus `pclk`. The role split by call count is also fragile: if only one init happens, only one timer role exists.

## Test/Build Signals
Signals include the info log describing chosen clock/prescaler, successful periodic IRQ setup for the event device, and 64-bit sched_clock/delay registration for the clocksource instance.
