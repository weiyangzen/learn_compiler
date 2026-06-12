# Research: sources/linux/arch/x86/kernel/acpi/boot.c

## Purpose
This file is the x86 ACPI boot coordinator. It owns early table discovery, MADT-driven CPU/APIC enumeration, SCI/GSI routing, ACPI-related DMI quirks, selected FADT/HPET/BGRT/SPCR boot parsing, and the exported x86 glue that other ACPI subsystems call during bring-up and hotplug.

## Important APIs/Data Structures
- `acpi_boot_table_init()`, `early_acpi_boot_init()`, and `acpi_boot_init()` define the staged boot sequence.
- MADT parsers such as `acpi_parse_madt()`, `acpi_parse_lapic()`, `acpi_parse_x2apic()`, `acpi_parse_ioapic()`, `acpi_parse_int_src_ovr()`, and `acpi_parse_mp_wake()` turn firmware tables into x86 topology and interrupt state.
- `isa_irq_to_gsi[]`, `acpi_irq_model`, `__acpi_register_gsi`, and `__acpi_unregister_gsi` hold the active interrupt-routing model.
- DMI tables `acpi_dmi_table[]` and `acpi_dmi_table_late[]` encode firmware-specific policy overrides.
- Exported glue includes `acpi_register_gsi()`, `acpi_gsi_to_irq()`, `acpi_map_cpu()`, `acpi_register_ioapic()`, `acpi_get_cpu_uid()`, `__acpi_acquire_global_lock()`, and `__acpi_release_global_lock()`.

## Control Flow
- `acpi_boot_table_init()` runs first: apply early DMI quirks, locate ACPI tables, and reserve them unless ACPI was disabled.
- `early_acpi_boot_init()` completes early table setup, checks the ACPI blacklist, parses `BOOT`, then performs the first MADT pass via `early_acpi_process_madt()` so LAPIC state exists early enough.
- `acpi_boot_init()` performs the fuller pass: late DMI quirks, FADT parsing, full MADT processing, optional HPET/BGRT parsing, PCI ACPI handoff, and SPCR console parsing.
- MADT handling splits into processor enumeration first and IOAPIC/SCI wiring second. If both LAPIC and IOAPIC parse successfully, the file switches the IRQ model to IOAPIC and marks SMP config as found.
- Command-line parsers (`acpi=...`, `pci=noacpi`, `acpi_sci=...`, timer-override flags) modify the above behavior before or during boot.

## Dependencies
- ACPI core table parsing and globals such as `acpi_gbl_FADT`, `acpi_table_parse_*()`, and ACPI table signatures.
- x86 APIC/IOAPIC, MP-table compatibility helpers, IRQ domain code, DMI, E820, HPET, early memremap, PCI ACPI init, and hypervisor/Xen hooks.
- `sleep.h` is used only to seed the low-level suspend callback pointer with `x86_acpi_suspend_lowlevel`.

## Integration Points
- Interrupt routing users call the exported GSI helpers instead of knowing whether PIC or IOAPIC mode won.
- CPU and IOAPIC hotplug code reaches back through `acpi_map_cpu()`, `acpi_unmap_cpu()`, `acpi_register_ioapic()`, and `acpi_unregister_ioapic()`.
- ACPI sleep code integrates through `acpi_suspend_lowlevel`.
- Xen PV uses `acpi_os_ioremap`, and generic ACPI code uses the global-lock helpers and root-pointer helpers exported here.

## Risks
- Firmware quirks dominate behavior: malformed MADT entries, bogus IRQ0 overrides, broken XSDT tables, invalid HPET addresses, and DMI-matched blacklists all change boot policy.
- Interrupt routing is lock-sensitive: IOAPIC hotplug and GSI mapping share `acpi_ioapic_lock`.
- The file assumes boot CPU feature visibility is representative enough for early MADT/APIC decisions.
- Hotplug visibility differs on native and virtualized systems; the code contains explicit hypervisor exceptions.

## Test/Build Signals
- Strong `#ifdef` partitioning means behavior changes materially with `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, `CONFIG_ACPI_HOTPLUG_*`, `CONFIG_HPET_TIMER`, `CONFIG_ACPI_SLEEP`, and Xen options.
- Early-boot parsing is observable through `pr_info()/pr_warn()/pr_err()` messages for MADT, HPET, SCI, and DMI quirks.
- The file exposes many exported symbols, so link-time and module consumers depend on these interfaces staying stable.
- `early_param()` handlers and init entry points are the main build/runtime signals; there are no dedicated selftests in this file.
