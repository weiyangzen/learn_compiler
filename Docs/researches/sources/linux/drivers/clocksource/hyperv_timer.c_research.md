# Research: sources/linux/drivers/clocksource/hyperv_timer.c

## Purpose
Clocksource and clockevent driver for `hyperv_timer` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: hv_stimer0_isr, hv_stimer0_percpu_isr, hv_ce_set_next_event, hv_ce_shutdown, hv_ce_set_oneshot, hv_stimer_init, hv_stimer_cleanup, hv_setup_stimer0_handler, hv_remove_stimer0_handler, hv_setup_stimer0_irq
- data structures: clock_event_device, ms_hyperv_tsc_page, clocksource
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
The implementation then revolves around hv_stimer0_isr, hv_stimer0_percpu_isr, hv_ce_set_next_event, hv_ce_shutdown, hv_ce_set_oneshot, hv_stimer_init. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework.

## Dependencies
- include dependencies: <linux/percpu.h>, <linux/cpumask.h>, <linux/clockchips.h>, <linux/clocksource.h>, <linux/sched_clock.h>, <linux/mm.h>, <linux/cpuhotplug.h>, <linux/interrupt.h>, <linux/irq.h>, <linux/acpi.h>, <linux/hyperv.h>, <linux/export.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on ACPI tables or ACPI-specific entry points when firmware, platform timer addresses, or errata data come from ACPI instead of DT

## Integration Points
- exported symbols: hv_stimer0_isr, hv_stimer_cleanup, hv_stimer_alloc, hv_stimer_legacy_init, hv_stimer_legacy_cleanup, hv_stimer_global_cleanup, hv_get_tsc_pfn, hv_get_tsc_page
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.

## Test/Build Signals
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
