# Research: sources/linux/arch/x86/pci/mmconfig_64.c

## Purpose
`mmconfig_64.c` implements the 64-bit x86 ECAM backend, keeping whole MMCONFIG bus ranges permanently mapped so config-space access can be lockless apart from RCU lookup.

## Important APIs/data structures
- `pci_dev_base()`: derives the MMIO address for a given segment/bus/devfn from `pci_mmcfg_region`.
- `mcfg_ioremap()`: maps a bus-range slice and adjusts the virtual base so bus offsets can be added directly.
- `pci_mmcfg_arch_map()` / `pci_mmcfg_arch_unmap()`: per-region mapping lifecycle.
- `pci_mmcfg_arch_init()`: maps all discovered regions and installs `raw_pci_ext_ops`.

## Control flow
Initialization walks `pci_mmcfg_list`, maps every region, and only enables ECAM if all maps succeed. Reads and writes just perform RCU lookup, compute the device base, and issue MMIO config accesses directly.

## Dependencies
It depends on the shared ECAM region list, `ioremap()/iounmap()`, and x86 MMIO config helpers. Region discovery and validation come from `mmconfig-shared.c`.

## Integration points
This file is the x86-64 implementation side of the common ECAM infrastructure. It is also reused by Numachip-derived logic conceptually, though Numachip overrides the raw ops separately.

## Risks
If any mapped region conflicts with real firmware or host-bridge behavior, the backend enables invalid config accesses across a large address range. Failure handling is all-or-nothing during init.

## Test/build signals
Successful ECAM enablement depends on `pci_mmcfg_arch_init()` returning true; failures emit `can't map ECAM at ...`. No dedicated tests exist in the file.
