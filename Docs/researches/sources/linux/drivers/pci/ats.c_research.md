# Research: sources/linux/drivers/pci/ats.c

## Purpose
`ats.c` implements PCIe Address Translation Services support and, when configured, Page Request Interface and PASID support. It discovers extended capabilities, validates whether devices may use them, enables/disables/restores hardware control bits, and exposes query helpers for IOMMU and virtualization users.

## Important APIs and Data Structures
- ATS APIs: `pci_ats_init()`, `pci_ats_supported()`, `pci_prepare_ats()`, `pci_enable_ats()`, `pci_disable_ats()`, `pci_restore_ats_state()`, `pci_ats_queue_depth()`, and `pci_ats_page_aligned()`.
- PRI APIs under `CONFIG_PCI_PRI`: `pci_pri_init()`, `pci_enable_pri()`, `pci_disable_pri()`, `pci_restore_pri_state()`, `pci_reset_pri()`, `pci_prg_resp_pasid_required()`, and `pci_pri_supported()`.
- PASID APIs under `CONFIG_PCI_PASID`: `pci_pasid_init()`, `pci_enable_pasid()`, `pci_disable_pasid()`, `pci_restore_pasid_state()`, `pci_pasid_features()`, `pci_max_pasids()`, and `pci_pasid_status()`.
- Per-device state fields include `ats_cap`, `ats_enabled`, `ats_stu`, `pri_cap`, `pri_enabled`, `pri_reqs_alloc`, `pasid_required`, `pasid_cap`, `pasid_enabled`, and `pasid_features`.

## Control Flow
Discovery functions find PCI extended capability offsets and cache them in `struct pci_dev`. ATS support is denied when the capability is absent, globally disabled, or the device is untrusted. ATS prepare/enable validate page shift, prevent double enable, program STU for physical functions, require virtual functions to match the physical function STU, then set the enable bit. Disable clears the enable bit and software state; restore reprograms saved state after reset or resume. PRI enable requires a stopped PF PRI capability, caps requested outstanding requests to hardware maximum, writes allocation, then enables. PASID enable rejects unsupported feature bits, missing EETLP/PASID TLP support, absent ACS path isolation, and virtual functions whose PF is not enabled, then writes PASID control.

## Dependencies
The file depends on PCI extended capability discovery, PCI config read/write helpers from `access.c`, bitfield helpers, PCIe ATS/PRI/PASID register definitions, SR-IOV physical/virtual function helpers, ACS path checking, and build symbols `CONFIG_PCI_PRI` and `CONFIG_PCI_PASID`.

## Integration Points
IOMMU drivers and SR-IOV code use these APIs to enable translation caching and page-fault/PASID flows. PCI core reset/resume paths use restore helpers. Kconfig ties `PCI_IOV`, `PCI_PRI`, and `PCI_PASID` to `PCI_ATS`, and the Makefile builds this file under `CONFIG_PCI_ATS`.

## Risks
ATS/PASID can affect DMA isolation, so the untrusted-device and ACS path checks are security-critical. PF/VF shared capability assumptions must be preserved: VFs share PF PRI/PASID configuration and require PF ATS STU setup. Double-enable/double-disable paths intentionally warn. Incorrect restore after reset can leave hardware and software state inconsistent.

## Test and Build Signals
Build coverage should include `CONFIG_PCI_ATS` alone, with `CONFIG_PCI_PRI`, with `CONFIG_PCI_PASID`, and with SR-IOV. Runtime validation includes capability discovery, rejection of untrusted devices, PF/VF STU mismatch errors, queue-depth queries, PRI request allocation limits, PASID unsupported-feature rejection, ACS path rejection, and correct restore after function reset or suspend/resume.
