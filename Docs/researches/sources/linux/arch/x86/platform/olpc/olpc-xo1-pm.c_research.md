# Research: sources/linux/arch/x86/platform/olpc/olpc-xo1-pm.c

## Purpose
This file implements XO-1 suspend-to-RAM wake control and poweroff behavior using CS5536 ACPI/PMS registers plus an Open Firmware sleep handoff.

## Important APIs/Data Structures
- Exported `olpc_xo1_pm_wakeup_set()` and `olpc_xo1_pm_wakeup_clear()` manage the wakeup mask shared with other XO-1 devices.
- `xo1_power_state_enter()` is the suspend entry point used by `platform_suspend_ops`.
- `xo1_do_sleep()` is the low-level sleep helper invoked from assembly.
- `xo1_power_off()` performs the CS5536 register sequence to cut power.
- Two platform drivers watch for `cs5535-pms` and `olpc-xo1-pm-acpi` resources.

## Control Flow
- Probe runs only on OLPC machines and captures I/O base addresses from two distinct platform devices.
- Once both PMS and ACPI bases are known, the code installs suspend ops and replaces `pm_power_off`.
- Suspend saves the current SCI mask, calls low-level assembly to sleep, and restores the mask on resume.
- `xo1_do_sleep()` programs the wake mask, calls into OFW using the current page tables, and performs a small RTC/POST sequence before returning.

## Dependencies
- Depends on CS5536 register definitions, OLPC platform detection, the EC wakeup mask contract, and the `do_olpc_suspend_lowlevel()` assembly routine.

## Integration Points
- Other XO-1 drivers, such as RTC and SCI code, call the exported wakeup-mask helpers.
- Hooks into global suspend and poweroff paths for XO-1 systems.

## Risks
- Hardware sequencing is very platform-specific; wrong base-address ordering or register writes can break suspend or poweroff completely.
- The file assumes OFW entry details and the paired wakeup assembly remain compatible.

## Test/Build Signals
- Built with `CONFIG_OLPC_XO1_PM`.
- Runtime success is reflected in “OLPC XO-1 support registered” and functioning suspend/poweroff behavior.
