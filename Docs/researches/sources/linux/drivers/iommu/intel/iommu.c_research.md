# Research: sources/linux/drivers/iommu/intel/iommu.c

## Purpose

`iommu.c` is the main Intel VT-d DMA-remapping implementation. It parses command-line policy, initializes remapping hardware after `dmar.c` discovers it, manages root/context/PASID translation setup, allocates paging domains, attaches and detaches devices, exposes IOMMU core operations, handles ATS/PRI/PASID device capabilities, manages reserved regions, supports suspend/resume and hotplug, and applies Intel platform quirks.

Where `dmar.c` discovers and services remapping units, this file makes them usable by the Linux IOMMU core.

## Important APIs/Data Structures

Global policy variables include `dmar_disabled`, `intel_iommu_sm`, `intel_iommu_enabled`, `intel_iommu_superpage`, `iommu_identity_mapping`, `iommu_skip_te_disable`, and `disable_igfx_iommu`. `intel_iommu_setup()` parses `intel_iommu=` boot parameters such as `on`, `off`, `igfx_off`, `sp_off`, `sm_on`, `sm_off`, and `tboot_noforce`.

Firmware resource models local to this file include `struct dmar_rmrr_unit`, `struct dmar_atsr_unit`, and `struct dmar_satc_unit`, stored in `dmar_rmrr_units`, `dmar_atsr_units`, and `dmar_satc_units`.

The primary IOMMU state comes from `struct intel_iommu`, while per-device state uses `struct device_domain_info`. Per-domain state uses `struct dmar_domain`, which overlays generic `struct iommu_domain` and generic page-table implementations for first-stage x86-64 page tables and second-stage VT-d page tables.

Public or externally used functions include `intel_iommu_init()`, `intel_iommu_shutdown()`, `dmar_parse_one_rmrr()`, `dmar_parse_one_atsr()`, `dmar_release_one_atsr()`, `dmar_check_one_atsr()`, `dmar_parse_one_satc()`, `dmar_iommu_hotplug()`, `dmar_iommu_notify_scope_dev()`, `device_block_translation()`, `domain_attach_iommu()`, `domain_detach_iommu()`, `paging_domain_compatible()`, `domain_add_dev_pasid()`, `domain_remove_dev_pasid()`, `intel_iommu_enable_iopf()`, `intel_iommu_disable_iopf()`, `iommu_calculate_agaw()`, `iommu_calculate_max_sagaw()`, `__iommu_flush_iotlb()`, `iommu_flush_write_buffer()`, `quirk_extra_dev_tlb_flush()`, and `ecmd_submit_sync()`.

The IOMMU core contract is `intel_iommu_ops`, with first-stage and second-stage domain contracts in `intel_fs_paging_domain_ops` and `intel_ss_paging_domain_ops`.

## Control Flow

Initialization starts in `intel_iommu_init()`. It may force-enable the IOMMU for tboot or platform opt-in, takes `dmar_global_lock`, initializes the DMAR table and device scopes, registers the PCI bus notifier, initializes debugfs, handles disabled/no-IOMMU policy, initializes RMRR/ATSR/SATC state, marks units that should not remap devices, and calls `init_dmars()`.

`init_dmars()` iterates discovered IOMMUs, disables unsupported or ignored units as needed, computes PASID limits, initializes queued or register-based invalidation, records pre-enabled translation state, allocates root entries, optionally copies translation tables from a previous kernel for kdump, checks SVM capability, programs root tables, sets up PRQ and fault interrupts, and leaves hardware ready for final translation enablement. After IOMMU devices are registered with sysfs/core APIs, `intel_iommu_init()` enables translation on active units and disables protected memory regions.

Device lookup flows through `device_lookup_iommu()`. It resolves real DMA devices and SR-IOV PFs, matches against active DRHD scopes or include-all units, handles downstream bridge scopes, applies dummy-IOMMU quirks, and returns the selected `intel_iommu` plus bus/devfn identity.

Device probing is implemented by `intel_iommu_probe_device()`. It allocates `device_domain_info`, records RID/segment/IOMMU, detects ATS/PASID/PRI capability, inserts ATS-capable devices in the per-IOMMU RID rbtree, allocates PASID tables and scalable-mode context when required, creates debugfs state, and returns the IOMMU core handle. `intel_iommu_probe_finalize()` enables PASID before ATS, enables ATS and PRI when possible, and assigns cache tags for default domains. `intel_iommu_release_device()` reverses those operations.

Domain allocation prefers first-stage paging in scalable mode through `intel_iommu_domain_alloc_first_stage()`, falling back to second-stage paging through `intel_iommu_domain_alloc_second_stage()`. These functions initialize generic page-table objects, compute address width and top level from hardware capabilities, adjust page-size bitmaps, and set flags for DMA incoherency, dirty tracking, nested parent behavior, and map-time IOTLB sync requirements.

Device attachment uses `intel_iommu_attach_device()`: block existing translation, verify domain compatibility with the target IOMMU, enable IOPF if needed, then call `dmar_domain_attach_device()`. The latter attaches a domain ID to the IOMMU, links the device into the domain, programs legacy context entries or scalable-mode PASID entries, assigns cache tags, and blocks translation on failure. `device_block_translation()` tears down context or PASID entries, unassigns cache tags, removes the device from the domain list, detaches the domain ID, and clears `info->domain`.

PASID attachment uses `intel_iommu_set_dev_pasid()`. It rejects unsupported hardware and copied contexts, checks domain compatibility, adds per-domain PASID metadata with `domain_add_dev_pasid()`, swaps IOPF ownership, programs first-stage or second-stage PASID entries, removes the old domain/PASID metadata, and creates per-PASID debugfs. Blocking or identity PASID domain operations tear down or set pass-through PASID entries.

Invalidation selection is made by `intel_iommu_init_qi()`, which assigns either queued invalidation functions from `dmar.c` or register-based invalidation functions from this file. Register-based context and IOTLB invalidation use `DMAR_CCMD_REG` and the IOTLB register block with `IOMMU_WAIT_OP()`. Page-table TLB sync flows through cache tags and `intel_iommu_tlb_sync()`.

Power management registers syscore suspend/resume handlers. Suspend flushes all active IOMMUs, disables translation, and saves fault interrupt registers. Resume re-enables queued invalidation, reprograms root entries, reenables translation, disables protected memory regions, and restores fault interrupt registers.

## Dependencies

The file depends on `dmar.c` for discovered DRHD lists, global locking, DMAR table initialization, device scope initialization, queued invalidation, fault interrupts, platform opt-in, and hotplug entry points. It depends on `iommu.h` for register definitions, capability helpers, descriptor builders, and shared structures.

Other internal Intel dependencies include PASID helpers from `pasid.h`, nested-domain allocation from the nested implementation through declarations in `iommu.h`, PRQ/IOPF helpers, cache-tag helpers, SVM allocation, PMU registration, and debugfs lifecycle hooks.

Kernel dependencies include PCI and ATS/PRI/PASID APIs, ACPI namespace devices, DMI quirks, tboot, DMA-IOMMU infrastructure, generic IOMMU core ops, generic page-table IOMMU code, xarray, IDA, RCU, spinlocks, syscore power management, and MMIO accessors.

## Integration Points

`intel_iommu_ops` registers the driver with the generic IOMMU core: blocked/release/identity domains, capability reporting, hardware info, paging domain allocation, SVA/nested allocation, device probe/finalize/release, reserved-region reporting, grouping, attach deferral, default domain selection, and page response.

`intel_fs_paging_domain_ops` and `intel_ss_paging_domain_ops` integrate generic page-table map/unmap operations with Intel-specific attach, PASID attachment, map-time sync, TLB sync, free, and cache-coherency enforcement.

`dmar_iommu_notify_scope_dev()` integrates PCI hotplug scope changes from `dmar.c` into RMRR, ATSR, and SATC units. `dmar_iommu_hotplug()` integrates ACPI DRHD hotplug into hardware add/remove setup.

Debugfs integration is explicit in probe/release and PASID add/remove paths. PMU/sysfs integration happens during IOMMU device registration, and fault/PRQ interrupt integration happens during `init_dmars()` and hotplug add.

## Risks

Hardware capability compatibility is central. First-stage, second-stage, nested, dirty-tracking, ATS, PRI, PASID, scalable mode, superpage, snoop control, and map-time sync requirements all depend on capability bits. Missing a compatibility check can program an invalid table entry or expose stale translations.

The attach/detach paths maintain several coupled data structures: domain ID allocation, xarray `iommu_array`, domain device lists, per-device `info->domain`, PASID metadata lists, cache tags, debugfs dentries, IOPF refcounts, and hardware context/PASID entries. Partial failure paths must unwind in the correct order.

Several paths rely on lock ordering between `dmar_global_lock`, `iommu->lock`, domain spinlocks, device rbtree locks, IOPF locks, and IOMMU group mutexes. The code intentionally drops `dmar_global_lock` around some device probe and PRQ allocation paths to avoid lock-order problems.

Kdump handling copies pre-existing translation tables. It refuses to change scalable-mode root-table format while translation remains enabled, tracks copied contexts with a bitmap, and tears down copied contexts lazily. Bugs here risk corrupting in-flight DMA during crash dump boot.

Device quirks can bypass or alter normal IOMMU behavior. The code guards many quirks with `risky_device()` to avoid applying them to untrusted external devices, and changes in quirk matching can affect security posture.

There are explicit comments indicating residual risk: debug page-table walks can race with unmap, dependent-device reference counting is weak for overlapping aliases, and second-stage force-coherence compatibility has a FIXME about locking.

## Test/Build Signals

Build coverage should include scalable mode on/off, `CONFIG_INTEL_IOMMU_DEFAULT_ON`, `CONFIG_INTEL_IOMMU_SCALABLE_MODE_DEFAULT_ON`, `CONFIG_SUSPEND`, `CONFIG_INTEL_IOMMU_DEBUGFS`, `CONFIG_INTEL_IOMMU_SVM`, IRQ remapping, and generic page-table support. The file imports `GENERIC_PT_IOMMU`, so namespace and page-table API changes are build-sensitive.

Boot signals include successful DMAR table parsing, queued or register-based invalidation selection, IOMMU sysfs registration under the `intel-iommu` attribute group, final `Intel(R) Virtualization Technology for Directed I/O` log line, and `intel_iommu_enabled` becoming set.

Runtime validation should cover default DMA domains, identity domains, blocked domains, first-stage and second-stage paging domains, PASID domain attachment, ATS/PRI enablement, IOPF enable/disable refcounting, reserved RMRR/MSI regions, suspend/resume, kdump table-copy boot, hotplug add/remove, and quirk behavior on matching hardware IDs.

Failure-path tests should inject allocation and hardware-operation failures around domain attach, PASID attach, root allocation, PRQ setup, fault IRQ setup, and IOMMU device registration to verify that translations are blocked and software metadata is unwound.
