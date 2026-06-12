# Research: sources/linux/drivers/clocksource/arm_global_timer.c

## Purpose
Clocksource and clockevent driver for `arm_global_timer` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: _gt_counter_read, gt_counter_read, gt_compare_set, gt_clockevent_shutdown, gt_clockevent_set_periodic, gt_clockevent_set_next_event, gt_clockevent_interrupt, gt_starting_cpu, gt_dying_cpu, gt_clocksource_read
- data structures: notifier_block, clock_event_device, clocksource, delay_timer, clk_notifier_data, gt_prescaler_config, clk
- static tables/arrays: gt_prescaler_configs
- macros/constants: GT_COUNTER0, GT_COUNTER1, GT_CONTROL, GT_CONTROL_TIMER_ENABLE, GT_CONTROL_COMP_ENABLE, GT_CONTROL_IRQ_ENABLE, GT_CONTROL_AUTO_INC, GT_CONTROL_PRESCALER_MASK, GT_INT_STATUS, GT_INT_STATUS_EVENT_FLAG
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as arm_gt, "arm,cortex-a9-global-timer",
			global_timer_of_register. The implementation then revolves around _gt_counter_read, gt_counter_read, gt_compare_set, gt_clockevent_shutdown, gt_clockevent_set_periodic, gt_clockevent_set_next_event. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/init.h>, <linux/interrupt.h>, <linux/bitfield.h>, <linux/clocksource.h>, <linux/clockchips.h>, <linux/cpu.h>, <linux/clk.h>, <linux/delay.h>, <linux/err.h>, <linux/io.h>, <linux/of.h>, <linux/of_irq.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems

## Integration Points
- init and registration hooks: arm_gt, "arm,cortex-a9-global-timer",
			global_timer_of_register
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
