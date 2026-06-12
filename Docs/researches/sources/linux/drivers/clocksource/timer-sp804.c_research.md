# Research: sources/linux/drivers/clocksource/timer-sp804.c

## Purpose
This file provides a common implementation for SP804-style timers, covering ARM reference SP804 blocks, Hisilicon's 64-bit variant, and Integrator-CP timer usage.

## Important APIs/Data Structures
Static family descriptors `arm_sp804_timer` and `hisi_sp804_timer` define register layout; `sp804_clkevt[]` stores per-timer MMIO views. Main APIs are `clocksource_mmio_init()`, `sched_clock_register()`, `register_current_timer_delay()`, `clockevents_config_and_register()`, `request_irq()`, and several `TIMER_OF_DECLARE()` hooks.

## Control Flow
`sp804_of_init()` maps a dual-timer block, disables both halves, initializes pointer metadata, chooses which half becomes the clockevent and which becomes the clocksource/sched_clock, and registers both. `integrator_cp_of_init()` reuses the same helpers but splits clocksource and clockevent initialization across two separate matching nodes.

## Dependencies
The file depends on OF MMIO/clock/IRQ parsing, the shared layout header `timer-sp.h`, optional ARM delay support, and generic timekeeping.

## Integration Points
It serves `"arm,sp804"`, `"hisilicon,sp804"`, and `"arm,integrator-cp-timer"` through different entry functions.

## Risks
Initialization is guarded by static state, so extra matching nodes are skipped after the first success for the generic SP804 path. The clocksource side always registers as a 32-bit read even for the 64-bit Hisilicon layout, so higher-width hardware is not fully exposed to the framework here.

## Test/Build Signals
Signals are correct clock retrieval, successful IRQ request, one timer half registered as clocksource/sched_clock, and the other as clockevent, plus delay-timer registration on ARM builds.
