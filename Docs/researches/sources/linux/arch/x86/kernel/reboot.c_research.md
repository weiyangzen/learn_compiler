# Research: sources/linux/arch/x86/kernel/reboot.c

## Purpose
- Implements x86 machine restart, halt, power-off, crash shutdown, and NMI-based CPU shootdown logic, including DMI-based reboot-method quirks and emergency virtualization teardown.

## Important APIs/Data Structures
- Global reboot state: `reboot_emergency`, `port_cf9_safe`, `machine_ops`, `crashing_cpu`, `waiting_for_crash_ipi`, `crash_ipi_issued`.
- DMI reboot selectors: `set_acpi_reboot()`, `set_bios_reboot()`, `set_efi_reboot()`, `set_pci_reboot()`, `set_kbd_reboot()`, plus `reboot_dmi_table`.
- Core reboot APIs: `machine_real_restart()`, `native_machine_emergency_restart()`, `native_machine_shutdown()`, `native_machine_restart()`, `machine_restart()` and peers.
- Crash/NMI support: `crash_nmi_callback()`, `nmi_shootdown_cpus()`, `run_crash_ipi_callback()`, `nmi_panic_self_stop()`.

## Control Flow
- Early init (`reboot_init()`) applies DMI-based reboot-method overrides unless the command line already selected a method.
- `native_machine_restart()` performs an orderly shutdown when possible, runs generic restart notifiers, then falls back to `native_machine_emergency_restart()`.
- Emergency restart loops through reboot methods in Windows-compatible preference order: ACPI, keyboard controller, EFI, BIOS real-mode restart, CF9, then triple fault.
- `native_machine_shutdown()` quiesces I/O APICs, stops other CPUs, shuts down LAPIC/HPET/IOMMU state, and coordinates encrypted-memory kexec hooks.
- On SMP crash/reboot paths, `nmi_shootdown_cpus()` installs an emergency local-NMI handler, sends NMI IPIs, waits for peers to stop, and leaves the callback installed permanently for one-shot safety.

## Dependencies
- Depends on DMI, ACPI reboot, EFI runtime, tboot, APIC/IO-APIC, LAPIC shutdown, kexec/crashdump paths, virtualization emergency-disable helpers, and low-level real-mode trampoline support.
- Integrates with `reboot_fixups_32.c` through the weak `mach_reboot_fixups()` hook.

## Integration Points
- Exports the architecture backend behind generic reboot/poweroff interfaces.
- The NMI shootdown hooks are also used by crash dumping and by the NMI core’s crash callback fastpath.

## Risks
- This code runs when the machine may already be inconsistent; locking and ordering assumptions are intentionally minimal.
- Reboot-method probing is platform-specific and falls through multiple destructive hardware mechanisms.
- NMI shootdown is one-shot by design; re-entry or partial completion is explicitly dangerous.

## Test/Build Signals
- `core_initcall(reboot_init)` establishes early quirk selection timing.
- Behavior is externally observable through reboot-method printk messages, crash-dump CPU shootdown, and successful restart/halt/poweroff outcomes.

