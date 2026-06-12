# Research: sources/linux/include/uapi/linux/reboot.h

## Purpose
Defines magic numbers and command constants for the Linux `reboot(2)` syscall ABI.

## Important APIs/Data Structures
Exports `LINUX_REBOOT_MAGIC1`, alternate magic2 values, and command constants for restart, halt, CAD on/off, power off, restart with string, software suspend, and kexec.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_REBOOT_H`, `LINUX_REBOOT_MAGIC1`, `LINUX_REBOOT_MAGIC2`, `LINUX_REBOOT_MAGIC2A`, `LINUX_REBOOT_MAGIC2B`, `LINUX_REBOOT_MAGIC2C`, `LINUX_REBOOT_CMD_RESTART`, `LINUX_REBOOT_CMD_HALT`, `LINUX_REBOOT_CMD_CAD_ON`, `LINUX_REBOOT_CMD_CAD_OFF`, `LINUX_REBOOT_CMD_POWER_OFF`, `LINUX_REBOOT_CMD_RESTART2`, `LINUX_REBOOT_CMD_SW_SUSPEND`, `LINUX_REBOOT_CMD_KEXEC`.

## Control Flow
Privileged userspace calls `reboot(magic1, magic2, cmd, arg)`; the kernel validates magic values, dispatches the command, and may use the optional argument for restart2.

## Dependencies
Standalone macro header with no external includes. Include guard: `_UAPI_LINUX_REBOOT_H`.

## Integration Points
Used by init systems, shutdown/reboot utilities, kexec tooling, suspend paths, and syscall tests.

## Risks
The magic and command values are fixed syscall ABI. Incorrect command use can power off or reboot the system, so tests and tooling usually need containment.

## Test/Build Signals
Signals include userspace compile tests, syscall constant checks, namespace/container-safe reboot tests where supported, and kexec/suspend command coverage in controlled environments.
