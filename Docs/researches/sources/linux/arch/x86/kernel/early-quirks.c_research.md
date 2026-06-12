# Research: sources/linux/arch/x86/kernel/early-quirks.c

## Purpose
This file applies very early chipset and platform quirks before the normal PCI subsystem is available. It scans bus 0 configuration space directly, identifies known bridges or devices, and patches timer, IOMMU, stolen-memory, interrupt-remapping, HPET, and Apple wireless-reset issues that must be handled during early boot.

## Important APIs/data structures
- Quirk handlers such as `fix_hypertransport_config()`, `via_bugs()`, `nvidia_bugs()`, `ati_bugs()`, `intel_remapping_check()`, `intel_graphics_quirks()`, `force_disable_hpet()`, and `apple_airport_reset()`.
- Intel graphics stolen-memory helpers and `struct intel_early_ops` tables for multiple GPU generations.
- `struct chipset early_qrk[]`: ID-to-handler dispatch table for the early scanner.
- `early_pci_scan_bus()`, `check_dev_quirk()`, and `early_quirks()`: scanning and dispatch entry points.

## Control flow
- `early_quirks()` performs a direct PCI scan of the early buses before the regular PCI core is initialized.
- For each discovered device, `check_dev_quirk()` matches it against `early_qrk[]` and runs the associated handler.
- Quirk handlers may toggle raw PCI config bits, disable problematic IOMMU or timer overrides, reserve Intel integrated graphics stolen memory/TSEG, mark IRQ remapping as broken for specific Intel revisions, or reset Apple Airport hardware through BCMA side effects.
- Intel graphics handling uses generation-specific ops tables to derive stolen-memory base and size before E820 manipulations can trample those ranges.

## Dependencies
- Direct PCI config-space accessors, ACPI timing flags, IO-APIC/APIC/HPET/IOMMU infrastructure, BCMA Apple device helpers, and Intel GPU PCI IDs.
- Early ioremap and E820 reservation support for stolen-memory handling.

## Integration points
- Influences global early-boot policy such as `acpi_skip_timer_override`, `gart_iommu_aperture_disabled`, HPET use, IRQ-remapping availability, and reserved graphics memory.
- Runs before the standard PCI quirks framework because some issues must be handled before timers or resource assignment.

## Risks
- This is invasive hardware-specific code executed very early with minimal infrastructure; incorrect device matching or register writes can break boot irrecoverably.
- The direct scan only has limited visibility and assumes chipset identity from bridge devices, so false matches are costly.
- Intel graphics stolen-memory calculations must remain synchronized with hardware generation details.

## Test/build signals
- Runtime signals are mostly informational logs about disabled timer overrides, IOMMU quirks, remapping problems, or stolen-memory reservations.
- Effective testing requires platform-specific hardware across the supported chipset families.
