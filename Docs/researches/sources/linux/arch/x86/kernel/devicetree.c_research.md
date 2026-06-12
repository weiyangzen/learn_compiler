# Research: sources/linux/arch/x86/kernel/devicetree.c

## Purpose
This file is the x86 bridge between flattened device tree data and platform setup. It records the initial DTB pointer, unflattens the tree, probes CE4100-style platform devices, and derives APIC, IO-APIC, HPET, NUMA, and PCI IRQ configuration from OF data when ACPI is disabled or absent.

## Important APIs/data structures
- `initial_dtb` and `add_dtb()`: capture DTB setup-data location from early boot.
- `x86_flattree_get_config()`: early DT mapping, verification, unflattening, and SMP parser hook installation.
- `pcibios_get_phb_of_node()` and `x86_of_pci_init()`: PCI/OF integration helpers.
- `dtb_lapic_setup()`, `dtb_cpu_setup()`, `dtb_ioapic_setup()`, and `dtb_setup_hpet()`: hardware-description import routines.
- `dt_irqdomain_alloc()` and `ioapic_irq_domain_ops`: OF IRQ domain glue for IO-APIC pins.

## Control flow
- `add_dtb()` stores the DTB payload address from boot setup data.
- `x86_flattree_get_config()` early-remaps enough of the blob to read its size, remaps the full blob if needed, verifies it, unflattens the tree, unmaps it, and if ACPI is disabled routes MP parsing to `x86_dtb_parse_smp_config()`.
- The SMP parser setup path imports HPET location, LAPIC address and mode, per-CPU APIC IDs/NUMA nodes, and IO-APIC descriptions from compatible nodes.
- Separately, `device_initcall(add_bus_probe)` probes CE4100-specific OF buses, while PCI helpers map bus roots and IRQs from OF properties.

## Dependencies
- OF/FDT core, OF address/IRQ/platform helpers, PCI OF glue, early memremap, APIC/IO-APIC subsystems, and x86 setup hooks.
- Optional HPET, local APIC, and PCI configuration support.

## Integration points
- Overrides `x86_init.mpparse.parse_smp_cfg` when DT is the authoritative hardware description.
- Registers APIC IDs with topology and NUMA code.
- Replaces `pcibios_enable_irq`/`disable_irq` with OF-aware callbacks on DT-configured x86 systems.

## Risks
- x86 DT is niche; malformed trees can leave APIC or IO-APIC setup incomplete.
- The code assumes certain Intel CE4100-compatible node names and layouts.
- Incorrect DT-derived APIC or IRQ mappings are catastrophic during early interrupt bring-up.

## Test/build signals
- Behavior is gated by `CONFIG_OF_EARLY_FLATTREE`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, `CONFIG_HPET_TIMER`, and `CONFIG_PCI`.
- Runtime signals include OF population, successful bus probing, and APIC/HPET/PCI IRQ initialization from DT without ACPI.
