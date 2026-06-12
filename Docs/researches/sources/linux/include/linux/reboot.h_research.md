# Research: sources/linux/include/linux/reboot.h

## Purpose
This header declares the kernel reboot, halt, poweroff, restart, emergency restart, and sys-off handler interfaces. It centralizes architecture hooks, notifier registration, reboot mode selection, and hardware-protection shutdown/reboot triggers.

## Important APIs/Data Structures
It defines `enum reboot_mode`, `enum reboot_type`, `enum sys_off_mode`, `struct sys_off_data`, and `enum hw_protection_action`. Important APIs include reboot/restart notifier registration, `machine_restart()`, `machine_halt()`, `machine_power_off()`, `kernel_restart()`, `kernel_halt()`, `kernel_power_off()`, sys-off registration helpers, `orderly_poweroff()`, `orderly_reboot()`, `hw_protection_trigger()`, and `emergency_restart()`.

## Control Flow
High-level kernel reboot paths prepare notifiers, migrate to the reboot CPU, invoke architecture-specific machine hooks, and dispatch sys-off handlers according to mode and priority. Device-managed sys-off helpers bind handler lifetime to a device. Hardware protection uses `__hw_protection_trigger()` with a selected action, while the inline wrapper requests the runtime default action.

## Dependencies
The header depends on notifier definitions, UAPI reboot constants, device declarations, architecture emergency restart support, and platform-specific machine operation implementations.

## Integration Points
It integrates with architecture code, platform power controllers, PMIC drivers, watchdog/emergency paths, sysfs or syscall reboot entry points, and thermal or hardware-protection code that must force shutdown or reboot.

## Risks
The reboot path has strict context constraints: some sys-off modes may sleep and others must not. Handler priorities must be chosen carefully to avoid preempting firmware/platform handlers. Emergency restart may be called from interrupt context and must use only safe low-level operations.

## Test/Build Signals
Build signals include architecture implementations of machine hooks and `asm/emergency-restart.h`. Runtime signals include notifier ordering, sys-off priority behavior, orderly shutdown fallback, emergency restart execution, and hardware-protection timeout behavior.
