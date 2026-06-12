# Research: sources/linux/drivers/ufs/host/ufshcd-pci.c

## Purpose
This file is the PCI glue driver for UFS host controllers. It handles generic PCI resource setup and provides Intel- and QEMU-specific UFSHCD variant operations for ACPI DSM reset, LTR/QoS, debugfs, crypto enable, lane/power quirks, MCQ setup, and PM transitions.

## Important APIs and Data Structures
`struct intel_host` stores DSM support bits, cached LTR registers, saved PM level, debugfs root, and reset GPIO. Variant op tables include `ufs_qemu_hba_vops`, `ufs_intel_cnl_hba_vops`, `ufs_intel_ehl_hba_vops`, `ufs_intel_lkf_hba_vops`, `ufs_intel_adl_hba_vops`, and `ufs_intel_mtl_hba_vops`. Important functions include `ufshcd_pci_probe()`, `ufshcd_pci_remove()`, `ufs_intel_common_init()`, `ufs_intel_device_reset()`, `intel_ltr_set()`, and QEMU MCQ helpers.

## Control Flow
PCI probe enables the device, requests regions, maps BAR space, sets DMA/mastering, allocates a UFS host, chooses vops from the PCI ID table, and calls `ufshcd_init()`. Intel init discovers ACPI DSM functions, optional reset GPIOs, exposes latency tolerance controls, and creates debugfs files. Intel link/power callbacks disable LCC, adjust lanes, apply PA_TACTIVATE quirks, and enable crypto after HCE. PM prepare/complete paths coordinate generic UFSHCD PM and Intel-specific saved system PM levels.

## Dependencies
The file depends on PCI core, UFSHCD core, ACPI DSM, GPIO descriptors, PM runtime, PM QoS latency tolerance, suspend helpers, debugfs, and MSI/MCQ definitions from the UFS core.

## Integration Points
It registers a `ufshcd` PCI driver with vendor/device IDs for Intel generations and QEMU. Intel vops integrate controller-specific behavior into the UFS core, while QEMU vops provide MCQ runtime register offsets and queue limits for virtualized UFS.

## Risks
DSM reset and GPIO reset are platform-description-sensitive. LTR writes are performed under runtime PM and must remain synchronized with cached values. Some Intel generations set broken auto-hibern8 or full-reset PM policies; applying the wrong vops to a PCI ID can cause resume or link failures. QEMU MCQ offsets and stride are assumed from emulated register layout.

## Test and Build Signals
Build requires PCI UFS support and optional ACPI/debugfs/GPIO paths. Runtime signals include successful BAR mapping, `ufshcd_init()` completion, debugfs LTR files for Intel devices, working latency tolerance writes, reset behavior via DSM or GPIO, suspend/resume with hibern8 recovery, and MCQ queue operation for QEMU.
