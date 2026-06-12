# Research: sources/linux/arch/sparc/kernel/pci_sun4v.h

## Purpose
Declares the sun4v PCI hypervisor call wrapper interface used by the virtual PCI backend. It is the C-visible contract between `pci_sun4v.c` and the assembly trap stubs in `pci_sun4v_asm.S`.

## Important APIs/data structures
- IOMMU mapping calls: `pci_sun4v_iommu_map()`, `pci_sun4v_iommu_demap()`, `pci_sun4v_iommu_getmap()`.
- Config-space calls: `pci_sun4v_config_get()`, `pci_sun4v_config_put()`.
- MSI queue calls: `pci_sun4v_msiq_conf()`, `pci_sun4v_msiq_info()`, `pci_sun4v_msiq_getvalid()`, `pci_sun4v_msiq_setvalid()`, `pci_sun4v_msiq_getstate()`, `pci_sun4v_msiq_setstate()`, `pci_sun4v_msiq_gethead()`, `pci_sun4v_msiq_sethead()`, `pci_sun4v_msiq_gettail()`.
- MSI/message calls: `pci_sun4v_msi_getvalid()`, `pci_sun4v_msi_setvalid()`, `pci_sun4v_msi_getmsiq()`, `pci_sun4v_msi_setmsiq()`, `pci_sun4v_msi_getstate()`, `pci_sun4v_msi_setstate()`, `pci_sun4v_msg_getmsiq()`, `pci_sun4v_msg_setmsiq()`, `pci_sun4v_msg_getvalid()`, `pci_sun4v_msg_setvalid()`.
- HV IOMMU v2 / ATU calls: `pci_sun4v_iotsb_conf()`, `pci_sun4v_iotsb_bind()`, `pci_sun4v_iotsb_map()`, `pci_sun4v_iotsb_demap()`.

## Control flow
- The header itself has no control flow, but every sun4v PCI operation passes through one of these declarations:
  - config accesses from `pci_common.c`,
  - DMA and IOMMU operations from `pci_sun4v.c`,
  - MSI queue and MSI state management from `pci_sun4v.c`.

## Dependencies
- Relies on SPARC and sun4v type definitions (`u64`, `unsigned long`).
- Implementations live in `pci_sun4v_asm.S`.

## Integration points
- Included by `pci_common.c` and `pci_sun4v.c`.
- Defines the stable internal ABI for all sun4v hypervisor-backed PCI operations.

## Risks
- The interface is very low level and status-code conventions are inconsistent across functions (`long`, `unsigned long`, `int`), so callers must know per-call semantics.
- Any signature drift from the assembly implementation would be catastrophic and may only show up at runtime.

## Test/build signals
- Build-time validation is limited to successful compilation and linkage with `pci_sun4v_asm.S`.
- Runtime validation depends on successful hypervisor calls during probe, config access, DMA, and MSI operations.
