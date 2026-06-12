# Research: sources/linux/drivers/clocksource/em_sti.c

## Purpose
Clocksource and clockevent driver for `em_sti` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: em_sti_read, em_sti_write, em_sti_enable, em_sti_disable, em_sti_count, em_sti_set_next, em_sti_interrupt, em_sti_start, em_sti_stop, em_sti_clocksource_read
- data structures: em_sti_priv, clk, platform_device, clock_event_device, clocksource, platform_driver
- static tables/arrays: em_sti_dt_ids
- macros/constants: STI_CONTROL, STI_COMPA_H, STI_COMPA_L, STI_COMPB_H, STI_COMPB_L, STI_COUNT_H, STI_COUNT_L, STI_COUNT_RAW_H, STI_COUNT_RAW_L, STI_SET_H
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as em_sti_init, em_sti_exit. The implementation then revolves around em_sti_read, em_sti_write, em_sti_enable, em_sti_disable, em_sti_count, em_sti_set_next. Probe-style drivers first acquire MMIO, clocks, IRQs, or firmware metadata, then populate framework structures and register them with the core subsystem. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework.

## Dependencies
- include dependencies: <linux/init.h>, <linux/platform_device.h>, <linux/spinlock.h>, <linux/interrupt.h>, <linux/ioport.h>, <linux/io.h>, <linux/clk.h>, <linux/irq.h>, <linux/err.h>, <linux/delay.h>, <linux/clocksource.h>, <linux/clockchips.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: em_sti_init, em_sti_exit
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Power-management and clock-gating paths must stay balanced across suspend, resume, and hotplug, or the timer may disappear while the kernel still trusts it.

## Test/Build Signals
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
