# Research: sources/linux/drivers/iommu/amd/init.c

## Purpose
This file implements AMD IOMMU hardware discovery and initialization. It detects IVRS ACPI tables, parses IVHD and IVMD records, allocates and programs per-segment and per-IOMMU data structures, enables hardware features, initializes PCI/sysfs/IOMMU core registration, sets up interrupts, handles suspend/resume, parses AMD IOMMU boot parameters, and exposes support helpers for PASID, performance counters, and SNP-related transitions.

## Important APIs/Data Structures
Local ACPI overlays include `struct ivhd_header`, `struct ivhd_entry`, and `struct ivmd_header`. Global policy/state includes `amd_iommu_pgtable`, `amd_iommu_gpt_level`, `amd_iommu_hpt_level`, `amd_iommu_guest_ir`, `amd_iommu_efr`, `amd_iommu_efr2`, `amd_iommu_hatdis`, `amd_iommu_snp_en`, `amd_iommu_np_cache`, `amd_iommu_iotlb_sup`, and `amd_iommu_pgsize_bitmap`. The state machine uses `enum iommu_init_state`. The implementation allocates `amd_iommu_pci_seg` tables, `amd_iommu` instances, command/event/PPR/GA buffers, DTE state, alias/rlookup/IRQ lookup tables, and unity maps.

## Control Flow
Early detection runs through `amd_iommu_detect()`, which checks global IOMMU disable state, SME compatibility, and IVRS presence, then assigns `x86_init.iommu.iommu_init = amd_iommu_init`. `amd_iommu_init()` drives `iommu_go_to_state(IOMMU_INITIALIZED)`. The state machine advances through IVRS detection, ACPI parsing, early hardware enablement, event-buffer allocation, PCI/IOMMU core registration, interrupt setup, and final initialized state.

ACPI parsing is multi-pass. It selects the highest supported IVHD type, finds highest BDF values to size segment tables, initializes IOMMU instances and device mappings from IVHD records, intersects global feature registers, performs late per-IOMMU setup, then parses IVMD memory definitions for unity/exclusion mappings. Hardware enabling programs flags, device tables, command buffers, exclusion or CWB ranges, GT/GA/XT/IRT-cache/2K-interrupt features, enables the IOMMU, and flushes caches. PCI initialization reads capabilities, validates feature consistency, enables PPR/IOPF support when available, handles errata, registers sysfs and IOMMU devices, initializes identity domains, sets default DMA-blocking DTEs, and flushes caches. Interrupt setup chooses INTCAPXT for x2APIC mode or MSI otherwise, then enables event, PPR, and GA/vAPIC logging where supported.

## Dependencies
The file depends on ACPI IVRS, PCI, x86 APIC/IRQ remapping, MSI, syscore suspend/resume, SME/SEV/SNP helpers, generic IOMMU core registration, generic page-table support through AMD policy state, IOMMU page allocation helpers, PPR/PASID/IOPF helpers from other AMD files, and optional GART fallback. It also consumes command-line setup hooks through `__setup`.

## Integration Points
External integration points include x86 DMA initialization through `amd_iommu_detect`, IRQ-remapping entry points `amd_iommu_prepare`, `amd_iommu_enable`, `amd_iommu_disable`, `amd_iommu_reenable`, and `amd_iommu_enable_faulting`, syscore suspend/resume hooks, IOMMU core device registration with `amd_iommu_ops`, debugfs setup on successful initialization, boot parameters `amd_iommu=`, `amd_iommu_intr=`, `amd_iommu_dump`, `ivrs_ioapic`, `ivrs_hpet`, and `ivrs_acpihid`, and exported SNP helpers.

## Risks
Initialization is highly order-sensitive: feature bits must be discovered before policy decisions, DTEs must be initialized before DMA can be allowed, event buffers and interrupts must be set up after hardware enablement, and SNP requires a narrow V1-page-table configuration. Kdump paths reuse prior kernel tables and buffers and can fail dangerously, especially with SNP. Firmware defects in IVRS tables are partially handled through checksum checks, command-line overrides, quirks, and errata workarounds, but wrong firmware data can still disable interrupt remapping or produce incorrect device ownership. The global state machine performs cleanup differently when IRQ remapping remains active, so failure paths need careful testing.

## Test/Build Signals
Build signals include successful compilation with AMD IOMMU, IRQ remapping, debugfs, GART fallback, and SEV/SNP combinations. Runtime signals include IVRS detection, printed global EFR/EFR2 values, correct page-table mode selection, successful early IOMMU enablement, event/PPR/GA log setup, PCI/sysfs registration as `ivhdN`, IOMMU core registration, interrupt remapping enablement, DMA isolation behavior, suspend/resume recovery, boot-parameter parsing, and performance-counter access when supported.
