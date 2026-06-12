# Research: sources/linux/arch/loongarch/kernel/reset.c

## Purpose
Implements machine halt, poweroff, and restart behavior for LoongArch using SMP stop, kernel reboot helpers, EFI reset, and ACPI reboot as available.

## Important APIs/data structures
- `machine_halt()`, `machine_power_off()`, and `machine_restart()` are the architecture reset hooks.
- Exported function pointer `pm_power_off` supports generic power-management integration.

## Control flow
- All three paths stop secondary CPUs on SMP systems and then diverge:
- Halt disables local interrupts, masks interrupt enable bits, flushes consoles, and idles forever.
- Poweroff optionally enables PCI wakeup, invokes generic kernel poweroff, then tries EFI shutdown before idling forever.
- Restart invokes generic restart, then prefers EFI warm/cold reboot depending on capsule state and finally ACPI reboot before idling forever.

## Dependencies
- Generic reboot/PM core, EFI reset services, ACPI reboot support, and LoongArch interrupt control.
- `smp_send_stop()` from `smp.c`.

## Integration points
- Exposes the architecture’s final fallback behavior when generic shutdown callbacks complete.

## Risks
- The functions assume firmware reset/poweroff hooks either succeed or the CPU can safely idle forever.
- Ordering between generic reboot hooks and firmware reset matters for capsule updates and platform-specific notifiers.

## Test/build signals
- Runtime-only behavior; observable through successful halt/poweroff/reboot on real firmware combinations.
