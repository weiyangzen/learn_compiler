# Research: sources/linux/arch/sparc/kernel/pci_impl.h

## Purpose
Defines the internal contract used by SPARC PCI host-controller drivers. The header centralizes the PBM data model, MSI callback interface, shared helper prototypes, and exported low-level config/MMIO symbols.

## Important APIs/data structures
- `struct sparc64_msiq_ops`: controller-supplied MSI queue operations (`get_head`, `dequeue_msi`, `set_head`, `msi_setup`, `msi_teardown`, queue allocation/build helpers).
- `struct sparc64_msiq_cookie`: binds a PBM pointer with a queue identifier for interrupt handlers.
- `struct pci_pbm_info`: core per-host-bridge state.
  - Hardware identity: `controller_regs`, `pbm_regs`, `sync_reg`, `portid`, `devhandle`, chip fields.
  - OF/platform identity: `op`, `ino_bitmap`, `name`.
  - Resource windows: `io_space`, `mem_space`, `mem64_space`, offsets, `busn`.
  - Config-space metadata: `config_space`, `config_space_reg_bits`, `pci_ops`.
  - MSI state: queue counts/ranges, address windows, bitmaps, IRQ tables, setup/teardown hooks, `msi_ops`.
  - DMA/cache state: `struct strbuf stc`, `struct iommu *iommu`.
  - Scan state: bus number range, `pci_bus`, NUMA node.
- Macros `PCI_STC_FLUSHFLAG_INIT()` and `PCI_STC_FLUSHFLAG_SET()` wrap streaming-buffer flush flags.

## Control flow
- This file has no executable logic beyond macros, but it shapes control flow throughout the subsystem:
  - Probe functions allocate/fill `struct pci_pbm_info`.
  - Common helpers consume PBM fields for config access, resource parsing, DMA setup, and error scans.
  - MSI-capable controllers provide a `sparc64_msiq_ops` implementation and call `sparc64_pbm_msi_init()`.

## Dependencies
- Linux PCI, MSI, types, spinlocks, and resource infrastructure.
- SPARC I/O, OF, and IOMMU headers.
- External implementations in controller sources and common PCI/MSI code.

## Integration points
- Included by every listed SPARC PCI controller implementation.
- Exports global roots and helpers: `pci_pbm_root`, `pci_num_pbms`, `pci_get_pbm_props()`, `pci_scan_one_pbm()`, error scanners, config accessor stubs, and `sun4u_pci_ops`/`sun4v_pci_ops`.
- The perf/power files do not use it; it is strictly the PCI-host-controller internal surface.

## Risks
- `struct pci_pbm_info` is large and shared across many drivers; changes can silently break controller-specific assumptions.
- Several fields are conditionally compiled under `CONFIG_PCI_MSI`, so code must match Kconfig guards carefully.
- No encapsulation exists around many PBM fields, making it easy for controller files to rely on undocumented invariants.

## Test/build signals
- The main signal is compile-time consistency: all controller files must agree on structure layout and helper prototypes.
- Link failures or field mismatches surface quickly because this header is on the hot path for every SPARC PCI host driver.
