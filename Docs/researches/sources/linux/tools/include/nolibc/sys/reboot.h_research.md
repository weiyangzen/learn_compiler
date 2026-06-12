# Research: sources/linux/tools/include/nolibc/sys/reboot.h

## Purpose

`sys/reboot.h` implements nolibc's `reboot()` wrapper around the Linux reboot syscall.

## Important APIs and Data Structures

Important APIs are `_sys_reboot()` and `reboot(int cmd)`. The public wrapper supplies `LINUX_REBOOT_MAGIC1`, `LINUX_REBOOT_MAGIC2`, and a null argument pointer automatically.

## Control Flow

`reboot()` calls `_sys_reboot()` with fixed magic values and the caller's command, then converts the integer result through `__sysret()`.

## Dependencies

The header includes `../nolibc.h`, `../sys.h`, and `<linux/reboot.h>` for magic constants and command values.

## Integration Points

It is included by `nolibc.h`, while `types.h` maps traditional `RB_*` constants to Linux reboot command constants.

## Risks

The syscall is privileged and destructive depending on the command, so tests must avoid actually rebooting the system. The wrapper only covers the simple `reboot(cmd)` shape, not arbitrary fourth-argument payloads.

## Test and Build Signals

Signals include compile tests for constants, failure-path tests expecting `EPERM` for unprivileged callers, and avoiding successful reboot commands in automated test runs.
