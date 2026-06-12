# Research: sources/linux/drivers/clocksource/arm_arch_timer.c

## Purpose
Clocksource and clockevent driver for `arm_arch_timer` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: early_evtstrm_cfg, arch_counter_get_width, raw_counter_get_cntpct_stable, arch_counter_get_cntpct_stable, arch_counter_get_cntpct, raw_counter_get_cntvct_stable, arch_counter_get_cntvct_stable, arch_counter_get_cntvct, arch_counter_read, arch_counter_read_cc
- data structures: clock_event_device, clocksource, cyclecounter, ate_acpi_oem_info, arch_timer_kvm_info, notifier_block, arm_smccc_res
- enums: clocksource_ids
- static tables/arrays: hisi_161010101_oem_info, ool_workarounds, broken_cval_midrs
- macros/constants: pr_fmt, MIN_ROLLOVER_SECS, __fsl_a008585_read_reg, __hisi_161010101_read_reg, __sun50i_a64_read_reg, arch_timer_check_ool_workaround, arch_timer_this_cpu_has_cntvct_wa, arch_timer_counter_has_wa
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as armv7_arch_timer, "arm,armv7-timer", arch_timer_of_init, armv8_arch_timer, "arm,armv8-timer", arch_timer_of_init, arch_timer_evtstrm_register. The implementation then revolves around early_evtstrm_cfg, arch_counter_get_width, raw_counter_get_cntpct_stable, arch_counter_get_cntpct_stable, arch_counter_get_cntpct, raw_counter_get_cntvct_stable. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework.

## Dependencies
- include dependencies: <linux/init.h>, <linux/kernel.h>, <linux/device.h>, <linux/smp.h>, <linux/cpu.h>, <linux/cpu_pm.h>, <linux/clockchips.h>, <linux/clocksource.h>, <linux/clocksource_ids.h>, <linux/interrupt.h>, <linux/kstrtox.h>, <linux/of_irq.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on ACPI tables or ACPI-specific entry points when firmware, platform timer addresses, or errata data come from ACPI instead of DT
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: armv7_arch_timer, "arm,armv7-timer", arch_timer_of_init, armv8_arch_timer, "arm,armv8-timer", arch_timer_of_init, arch_timer_evtstrm_register
- exported symbols: arch_timer_read_counter, timer_unstable_counter_workaround, kvm_arch_ptp_get_crosststamp
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- contributes a sched_clock reader used by tracing, printk timestamps, and scheduler time accounting
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Per-CPU timer setup is hotplug-sensitive, so partial registration or teardown can leave some CPUs without a working local event source.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
