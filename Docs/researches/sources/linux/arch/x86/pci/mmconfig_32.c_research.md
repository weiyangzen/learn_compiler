# Research: sources/linux/arch/x86/pci/mmconfig_32.c

## Purpose
`mmconfig_32.c` implements 32-bit x86 ECAM access using a single fixmap window that is retargeted to the last requested bus/device.

## Important APIs/data structures
- `pci_mmcfg`: exported `struct pci_raw_ops` for extended config-space access.
- `mmcfg_last_accessed_device` and `mmcfg_last_accessed_cpu`: cache the current fixmap target.
- `pci_exp_set_dev_base()`: reprograms `FIX_PCIE_MCFG` under `pci_config_lock`.
- `pci_mmcfg_arch_init()`: installs ECAM ops into `raw_pci_ext_ops`.

## Control flow
Each read/write validates bounds, looks up the matching `pci_mmcfg_region`, takes `pci_config_lock`, retargets the fixmap if needed, then performs a byte/word/dword MMIO config access through the fixed virtual slot. Unmap simply invalidates the cached target.

## Dependencies
It relies on `pci_mmconfig_lookup()` from the shared ECAM list, fixmap support, `pci_config_lock`, and MMIO config accessors from the x86 PCI layer.

## Integration points
The shared MMCONFIG discovery code decides which regions exist; this file supplies the 32-bit mapping/access implementation used once ECAM is selected.

## Risks
Because only one fixmap slot exists, correctness depends on serialization by `pci_config_lock`. Any caller bypassing that assumption would risk reading or writing the wrong device.

## Test/build signals
Boot log `PCI: Using ECAM for extended config space` confirms activation. Build integration happens through `pci_mmcfg_arch_init()` and the shared `pci_mmcfg` raw ops object.
