# Research: sources/linux/arch/powerpc/platforms/powernv/pci.c

## Purpose
`pci.c` provides common PowerNV PCI support outside the PHB-specific IODA implementation: OPAL-based slot/power queries, PHB diagnostic-data dumping, config-space access wrappers, EEH-aware config checks, table allocation, and top-level PowerNV PCI initialization.

## Important APIs/Data Structures
- Slot/power helpers: `pnv_pci_get_slot_id()`, `pnv_pci_get_device_tree()`, `pnv_pci_get_presence_state()`, `pnv_pci_get_power_state()`, `pnv_pci_set_power_state()`.
- Diagnostic helpers: `pnv_pci_dump_phb_diag_data()` plus per-model pretty-printers for P7IOC/PHB3/PHB4.
- Config access path: `pnv_pci_cfg_read()`, `pnv_pci_cfg_write()`, `pnv_pci_read_config()`, `pnv_pci_write_config()`, and exported `struct pci_ops pnv_pci_ops`.
- `pnv_pci_table_alloc()`: allocates and initializes a PowerNV IOMMU table object.

## Control Flow
- Top-level `pnv_pci_init()` skips everything if OPAL firmware is absent, disables generic PCIe portbus services, then scans DT for IODA2, IODA3, and NPU2 OpenCAPI PHBs and initializes each through `pci-ioda.c`.
- Config-space reads/writes resolve `pci_dn`, enforce EEH blocking where configured, perform OPAL config transactions, and optionally trigger EEH state checks on suspicious results.
- Diagnostic dump helpers decode firmware-provided PHB error buffers and log only meaningful fields.
- `pnv_pci_shutdown()` walks all PHBs and delegates to controller shutdown ops.

## Dependencies
- Linux PCI core, EEH, MSI/IOMMU support, PowerPC PCI host bridge abstractions.
- OPAL PCI config, power-state, and diagnostic-data firmware APIs.
- PHB-specific initialization from `pci-ioda.c`.

## Integration Points
- Exports `pnv_pci_ops` and several helper symbols used by platform code and modules.
- `ppc_md` and host bridge structures rely on this file for generic config access.
- `pci-ioda.c` uses `pnv_pci_dump_phb_diag_data()` and `pnv_pci_table_alloc()`.

## Risks
- Config-space error interpretation is entangled with EEH behavior; false positives or missed checks can confuse recovery.
- Power-state changes use async OPAL completions and may return either a status or a message payload depending on caller usage.

## Test/Build Signals
- Boot-time signal is successful PHB discovery and initialization from `pnv_pci_init()`.
- Config-space path correctness is exercised indirectly by normal PCI enumeration and EEH scenarios.
