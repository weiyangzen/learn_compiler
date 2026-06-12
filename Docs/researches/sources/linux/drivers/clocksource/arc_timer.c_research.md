# Research: sources/linux/drivers/clocksource/arc_timer.c

## Purpose
Clocksource and clockevent driver for `arc_timer` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: arc_get_timer_clk, arc_read_gfrc, arc_gfrc_clock_read, arc_cs_setup_gfrc, arc_read_rtc, arc_rtc_clock_read, arc_cs_setup_rtc, arc_read_timer1, arc_timer1_clock_read, arc_cs_setup_timer1
- data structures: clk, clocksource, mcip_bcr, bcr_timer, clock_event_device
- macros/constants: AUX_RTC_CTRL, AUX_RTC_LOW, AUX_RTC_HIGH
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as arc_gfrc, "snps,archs-timer-gfrc", arc_cs_setup_gfrc, arc_rtc, "snps,archs-timer-rtc", arc_cs_setup_rtc, arc_clkevt, "snps,arc-timer", arc_of_timer_init. The implementation then revolves around arc_get_timer_clk, arc_read_gfrc, arc_gfrc_clock_read, arc_cs_setup_gfrc, arc_read_rtc, arc_rtc_clock_read. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework.

## Dependencies
- include dependencies: <linux/interrupt.h>, <linux/bits.h>, <linux/clk.h>, <linux/clk-provider.h>, <linux/clocksource.h>, <linux/clockchips.h>, <linux/cpu.h>, <linux/of.h>, <linux/of_irq.h>, <linux/sched_clock.h>, <soc/arc/timers.h>, <soc/arc/mcip.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems

## Integration Points
- init and registration hooks: arc_gfrc, "snps,archs-timer-gfrc", arc_cs_setup_gfrc, arc_rtc, "snps,archs-timer-rtc", arc_cs_setup_rtc, arc_clkevt, "snps,arc-timer", arc_of_timer_init
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Busy-wait loops rely on hardware lock or status bits; if firmware or silicon never signals completion, the CPU can spin indefinitely during early boot or clock enable.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
