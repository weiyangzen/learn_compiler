# Research: sources/linux/arch/x86/pci/intel_mid.c

## Purpose
`intel_mid.c` implements Intel MID/Moorestown/Lincroft PCI behavior, combining MMCONFIG access, selective type-1 access, fixed-BAR handling, special IRQ mapping, and SoC-specific device power quirks.

## Important APIs/data structures
- `fixed_bar_cap()`: scans PCIe extended capabilities for Intel’s fixed-BAR vendor capability.
- `type1_access_ok()`: guards unsafe type-1 cycles on early Lincroft silicon.
- `intel_mid_pci_ops`: custom root `pci_ops`.
- `intel_mid_pci_irq_enable()` / `intel_mid_pci_irq_disable()`: GSI-to-IRQ mapping path.
- PCI fixups `pci_d3delay_fixup`, `mid_power_off_devices`, and `pci_fixed_bar_fixup`.

## Control flow
Init enables late MMCONFIG setup, swaps in the MID root ops, installs IRQ callbacks, sets SoC mode, and leaves generic PCI init enabled. Reads prefer type-1 only for a small safe subset; writes special-case ROM BAR suppression and fixed-BAR size emulation. Final fixups then zero D3hot delay for fake PCI devices, pre-stage SoC power-off states, and mark fixed BARs immovable.

## Dependencies
It depends on ECAM support, `pci_direct_conf1`, ACPI noirq handling, IO-APIC GSI mapping helpers, Intel MID power helpers, and x86 CPU model matching.

## Integration points
This file is a platform override installed via `x86_init`. It changes both root config-space behavior and IRQ enable/disable behavior for the generic PCI core.

## Risks
The split between type-1 and ECAM access is hardware-bug driven and fragile. Incorrect classification can hang hardware or corrupt BAR sizing. The SoC-only fixups are also guarded by a runtime flag to avoid damaging non-MID systems in a shared kernel.

## Test/build signals
Runtime signal is `Intel MID platform detected, using MID PCI ops`. Successful IRQ enablement appears through GSI mapping, and fixed-BAR systems should show immovable resources instead of relocation.
