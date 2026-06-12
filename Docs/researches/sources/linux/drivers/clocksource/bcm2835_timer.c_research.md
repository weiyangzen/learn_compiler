# Research: sources/linux/drivers/clocksource/bcm2835_timer.c

## Purpose
Clockevent-oriented timer driver for `bcm2835_timer` hardware. It focuses on programming interrupts for periodic or one-shot tick delivery.

## Important APIs/Data Structures
- functions: bcm2835_sched_read, bcm2835_time_set_next_event, bcm2835_time_interrupt, bcm2835_timer_init
- data structures: bcm2835_timer, clock_event_device
- macros/constants: REG_CONTROL, REG_COUNTER_LO, REG_COUNTER_HI, REG_COMPARE, MAX_TIMER, DEFAULT_TIMER
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as bcm2835, "brcm,bcm2835-system-timer",
			bcm2835_timer_init. The implementation then revolves around bcm2835_sched_read, bcm2835_time_set_next_event, bcm2835_time_interrupt, bcm2835_timer_init. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/bitops.h>, <linux/clockchips.h>, <linux/clocksource.h>, <linux/interrupt.h>, <linux/irqreturn.h>, <linux/kernel.h>, <linux/module.h>, <linux/of.h>, <linux/of_address.h>, <linux/of_irq.h>, <linux/slab.h>, <linux/string.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: bcm2835, "brcm,bcm2835-system-timer",
			bcm2835_timer_init
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
