# Research: sources/linux/arch/sh/boards/mach-sh03/rtc.c

## Purpose
Board-support code for the SH03 platform at `sources/linux/arch/sh/boards/mach-sh03/rtc.c`. It provides the board-specific setup needed before generic SuperH subsystems can run.

## Important APIs/Data Structures
- Functions or entry points: `sh03_rtc_gettimeofday`, `set_rtc_mmss`, `sh03_rtc_settimeofday`, `sh03_time_init`.
- Data structures: `rtc_class_ops`.
- Key macros or constants: `RTC_BASE`, `RTC_SEC1`, `RTC_SEC10`, `RTC_MIN1`, `RTC_MIN10`, `RTC_HOU1`, `RTC_HOU10`, `RTC_WEE1`, ....

## Control Flow
Initialization is anchored by initcall hooks such as `sh03_time_init`. Within the file, the main callable steps revolve around `sh03_rtc_gettimeofday`, `set_rtc_mmss`, `sh03_rtc_settimeofday`, `sh03_time_init`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/time.h>`, `<linux/bcd.h>`, `<linux/spinlock.h>`, `<linux/io.h>`, `<linux/rtc.h>`, ....
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `PCI core structures`, `platform-device registration`.

## Integration Points
- Connects SH03-specific setup to the generic SH board and RTC subsystems.
- Call-level integration is visible through symbols such as `sh03_rtc_gettimeofday`, `set_rtc_mmss`, `sh03_rtc_settimeofday`, `sh03_time_init`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`sh03_time_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
