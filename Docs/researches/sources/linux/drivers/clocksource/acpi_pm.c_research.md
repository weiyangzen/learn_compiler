# Research: sources/linux/drivers/clocksource/acpi_pm.c

## Purpose
Clocksource-oriented driver for `acpi_pm` hardware. It focuses on turning a hardware counter into a generic Linux timekeeping source.

## Important APIs/Data Structures
- functions: read_pmtmr, acpi_pm_read_verified, acpi_pmtmr_register_suspend_resume_callback, acpi_pmtmr_unregister_suspend_resume_callback, acpi_pm_suspend, acpi_pm_resume, acpi_pm_read, acpi_pm_good_setup, acpi_pm_read_slow, acpi_pm_need_workaround
- data structures: clocksource
- macros/constants: PMTMR_EXPECTED_RATE, verify_pmtmr_rate, ACPI_PM_MONOTONICITY_CHECKS, ACPI_PM_READ_CHECKS
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.

## Control Flow
The implementation then revolves around read_pmtmr, acpi_pm_read_verified, acpi_pmtmr_register_suspend_resume_callback, acpi_pmtmr_unregister_suspend_resume_callback, acpi_pm_suspend, acpi_pm_resume. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it.

## Dependencies
- include dependencies: <linux/acpi_pmtmr.h>, <linux/clocksource.h>, <linux/timex.h>, <linux/errno.h>, <linux/init.h>, <linux/pci.h>, <linux/delay.h>, <asm/io.h>, <asm/time.h>, <asm/mach_timer.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on ACPI tables or ACPI-specific entry points when firmware, platform timer addresses, or errata data come from ACPI instead of DT

## Integration Points
- exported symbols: acpi_pmtmr_register_suspend_resume_callback, acpi_pmtmr_unregister_suspend_resume_callback

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.

## Test/Build Signals
- Basic coverage is that `acpi_pm.c` compiles and links with callers of read_pmtmr, acpi_pm_read_verified, acpi_pmtmr_register_suspend_resume_callback, acpi_pmtmr_unregister_suspend_resume_callback.
