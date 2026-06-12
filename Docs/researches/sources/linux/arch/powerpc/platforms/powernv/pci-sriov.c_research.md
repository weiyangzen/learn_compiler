# Research: sources/linux/arch/powerpc/platforms/powernv/pci-sriov.c

## Purpose
`pci-sriov.c` adds the PowerNV-specific SR-IOV logic needed to map each VF into a separate PE using PHB M64 BAR table programming.

## Important APIs/Data Structures
- `struct pnv_iov_data`: per-PF SR-IOV bookkeeping stored in `pdev->dev.archdata.iov_data`.
- `pnv_pci_ioda_fixup_iov_resources()`: rewrites PF VF BAR sizing/allocation assumptions so Linux places them in M64-compatible regions.
- `pnv_pci_iov_resource_alignment()`: overrides VF BAR alignment to match segmented-window requirements.
- `pnv_pci_vf_assign_m64()`, `pnv_ioda_setup_vf_PE()`, `pnv_pci_vf_resource_shift()`: core M64 window, PE, and BAR-offset machinery.
- `pnv_pcibios_sriov_enable()` / `pnv_pcibios_sriov_disable()`: architecture hooks used by the generic SR-IOV core.

## Control Flow
- At PF probe time, `pnv_pci_ioda_fixup_iov()` allocates `pnv_iov_data` and expands/marks VF BAR resources so the PCI allocator can place them in usable M64 space.
- When userspace enables VFs, `pnv_pci_sriov_enable()` allocates a contiguous PE range, assigns M64 window mappings in either segmented or single-PE mode, shifts PF VF BAR start addresses if needed, then configures one PE and DMA setup per VF.
- When userspace disables VFs, `pnv_pci_sriov_disable()` releases VF PEs, unshifts resources, and frees M64 windows.
- VF probe-time fixup simply attaches the real `pci_dev` pointer to the preallocated VF PE.

## Dependencies
- Generic PCI SR-IOV core hooks and VF helper functions.
- PowerNV IODA PE/DMA helpers from `pci-ioda.c`.
- OPAL M64 window programming APIs.

## Integration Points
- Hooked into `ppc_md.pcibios_fixup_sriov`, `pcibios_iov_resource_alignment`, and the PowerPC SR-IOV enable/disable callbacks from `pnv_pci_init_ioda_phb()`.
- Depends on the PHB being IODA2-class; other PHB types reject SR-IOV enable.

## Risks
- The resource-shifting scheme is elaborate and can fail if PE ranges or M64 windows are scarce.
- Single-PE mapping mode consumes many M64 BAR entries and is constrained by firmware alignment rules.
- The code assumes contiguous PE allocation for VFs and carefully reserves holes in resource trees to avoid later overlap.

## Test/Build Signals
- Functional validation is enabling/disabling VFs successfully while each VF gets a valid PE and DMA window.
- Error logs clearly distinguish unsupported BAR layouts, lack of PE space, and lack of M64 window resources.
