# Research: sources/linux/drivers/clocksource/dw_apb_timer.c

## Purpose
Clocksource and clockevent driver for `dw_apb_timer` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: ced_to_dw_apb_ced, clocksource_to_dw_apb_clocksource, apbt_readl, apbt_writel, apbt_readl_relaxed, apbt_writel_relaxed, apbt_eoi, dw_apb_clockevent_irq, apbt_enable_int, apbt_shutdown
- data structures: clock_event_device, dw_apb_clock_event_device, dw_apb_clocksource
- macros/constants: APBT_MIN_PERIOD, APBT_MIN_DELTA_USEC, APBTMR_N_LOAD_COUNT, APBTMR_N_CURRENT_VALUE, APBTMR_N_CONTROL, APBTMR_N_EOI, APBTMR_N_INT_STATUS, APBTMRS_INT_STATUS, APBTMRS_EOI, APBTMRS_RAW_INT_STATUS
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
The implementation then revolves around ced_to_dw_apb_ced, clocksource_to_dw_apb_clocksource, apbt_readl, apbt_writel, apbt_readl_relaxed, apbt_writel_relaxed. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/dw_apb_timer.h>, <linux/delay.h>, <linux/kernel.h>, <linux/interrupt.h>, <linux/irq.h>, <linux/io.h>, <linux/slab.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
