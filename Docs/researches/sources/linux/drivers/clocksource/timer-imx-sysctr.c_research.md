# Research: sources/linux/drivers/clocksource/timer-imx-sysctr.c

## Purpose
This file turns the NXP system counter compare channel into a oneshot clockevent source for i.MX platforms that already have a system counter block.

## Important APIs/Data Structures
`struct sysctr_private` stores the compare-control image and the low/high counter offsets for different SoCs. The driver is built around a static `struct timer_of to_sysctr` plus `clockevents_config_and_register()` and `TIMER_OF_DECLARE()`.

## Control Flow
`__sysctr_timer_init()` allocates private state, initializes `timer_of`, optionally divides the advertised clock by three, and snapshots the compare-control register. The SoC-specific init functions set the counter register offsets and then register the clockevent; IRQs disable the compare channel to acknowledge the interrupt before calling the event handler.

## Dependencies
It relies on the `timer-of` helper for clock, base, and IRQ setup, and on DT properties such as `nxp,no-divider`.

## Integration Points
The file exports two DT entry points, one for `"nxp,sysctr-timer"` and one for `"nxp,imx95-sysctr-timer"`, with the latter using alternate counter offsets.

## Risks
There is no separate clocksource here, so the code assumes another subsystem already owns system-wide timekeeping. The static global `to_sysctr` also means the implementation is effectively single-instance.

## Test/Build Signals
Expected build/runtime signals are successful `timer_of_init()`, the correct post-divider rate, and stable oneshot interrupts across both offset layouts.
