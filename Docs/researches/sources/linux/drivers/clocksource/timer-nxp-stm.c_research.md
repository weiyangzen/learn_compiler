# Research: sources/linux/drivers/clocksource/timer-nxp-stm.c

## Purpose
This file implements the NXP System Timer Module as a per-instance clocksource plus per-CPU clockevent framework, mainly targeting multi-core S32G-class systems.

## Important APIs/Data Structures
`struct stm_timer` stores base, rate, saved counter, pending delta, clockevent, clocksource, and a module-use refcount. The file uses `clocksource_register_hz()`, `sched_clock_register()`, `devm_request_irq()`, `clockevents_config_and_register()`, `cpuhp_setup_state()`, and a `builtin_platform_driver()`.

## Control Flow
Each platform-device probe maps one STM, gets its IRQ and clock, registers a clocksource on that instance, partially initializes a clockevent for one CPU slot, and increments the global instance count. Once enough instances exist for all CPUs, a CPU hotplug callback finishes clockevent registration and IRQ affinity; the interrupt handler rearms periodic mode in software because the hardware compare channel is not truly oneshot.

## Dependencies
The driver depends on devm-managed platform resources, OF matching, CPU hotplug, IRQ affinity, and the generic timekeeping frameworks.

## Integration Points
It binds to `"nxp,s32g2-stm"` and intentionally uses one STM instance per CPU rather than sharing a single module across all CPUs.

## Risks
The driver assumes a close relationship between number of probed STM blocks and number of possible CPUs; extra instances are ignored, while missing instances prevent per-CPU event completion. Event scheduling also has an explicit wraparound/too-small-delta failure mode returning `-ETIME`.

## Test/Build Signals
Useful signals are successful devm clocksource registration, sched_clock registration, per-CPU hotplug activation, and no IRQ-affinity failures during CPU start.
