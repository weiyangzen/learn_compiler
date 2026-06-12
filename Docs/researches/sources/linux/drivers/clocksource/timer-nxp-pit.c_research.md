# Research: sources/linux/drivers/clocksource/timer-nxp-pit.c

## Purpose
This file supports NXP PIT hardware by assigning channel 2 as a clocksource and channel 3 as a per-CPU clockevent, with support for SoCs that instantiate more than one PIT block.

## Important APIs/Data Structures
`struct pit_timer` stores channel bases, event and source devices, and rate; per-CPU pointers track which PIT belongs to which CPU. Important APIs are `clocksource_register_hz()`, `sched_clock_register()`, `request_irq()`, `clockevents_config_and_register()`, `cpuhp_setup_state()`, `builtin_platform_driver()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`pit_timer_init()` maps the block, gets the clock/IRQ, disables the module, registers the channel-2 clocksource, prepares the per-CPU event on channel 3, re-enables the module, and installs CPU hotplug callbacks once enough instances have been collected. On CPU start, IRQ affinity is forced and the clockevent is finally registered.

## Dependencies
The file depends on OF clocks, MMIO, IRQ affinity support, CPU hotplug, and the generic timer frameworks.

## Integration Points
`"fsl,vf610-pit"` can initialize directly through `TIMER_OF_DECLARE`, while `"nxp,s32g2-pit"` goes through the platform driver and adjusts `max_pit_instances` to 2.

## Risks
The hardware lacks a true oneshot mode, so the interrupt handler must explicitly disable channel 3 after oneshot delivery. The design also relies on enough PIT instances being probed to cover CPUs before the hotplug state is installed.

## Test/Build Signals
Signals are successful channel assignment, sched_clock registration from channel 2, IRQ affinity being forced per CPU, and hotplug state setup once the expected number of PIT instances has appeared.
