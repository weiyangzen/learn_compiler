# Research: sources/linux/drivers/clocksource/exynos_mct.c

## Purpose
Clocksource and clockevent driver for `exynos_mct` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: exynos4_mct_write, exynos4_mct_frc_start, exynos4_read_count_64, exynos4_read_count_32, exynos4_frc_read, exynos4_frc_resume, exynos4_read_sched_clock, exynos4_read_current_timer, exynos4_clocksource_init, exynos4_mct_comp0_stop
- data structures: mct_clock_event_device, clock_event_device, clocksource, delay_timer, clk
- static tables/arrays: local_idx
- macros/constants: EXYNOS4_MCTREG, EXYNOS4_MCT_G_CNT_L, EXYNOS4_MCT_G_CNT_U, EXYNOS4_MCT_G_CNT_WSTAT, EXYNOS4_MCT_G_COMP0_L, EXYNOS4_MCT_G_COMP0_U, EXYNOS4_MCT_G_COMP0_ADD_INCR, EXYNOS4_MCT_G_TCON, EXYNOS4_MCT_G_INT_CSTAT, EXYNOS4_MCT_G_INT_ENB
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as exynos4210, "samsung,exynos4210-mct", mct_init_spi, exynos4412, "samsung,exynos4412-mct", mct_init_ppi. The implementation then revolves around exynos4_mct_write, exynos4_mct_frc_start, exynos4_read_count_64, exynos4_read_count_32, exynos4_frc_read, exynos4_frc_resume. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/interrupt.h>, <linux/irq.h>, <linux/err.h>, <linux/clk.h>, <linux/clockchips.h>, <linux/cpu.h>, <linux/delay.h>, <linux/percpu.h>, <linux/of.h>, <linux/of_irq.h>, <linux/of_address.h>, <linux/clocksource.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: exynos4210, "samsung,exynos4210-mct", mct_init_spi, exynos4412, "samsung,exynos4412-mct", mct_init_ppi
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.
- Per-CPU timer setup is hotplug-sensitive, so partial registration or teardown can leave some CPUs without a working local event source.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
