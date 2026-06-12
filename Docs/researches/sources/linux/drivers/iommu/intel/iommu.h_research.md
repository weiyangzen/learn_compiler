# Research: sources/linux/drivers/iommu/intel/iommu.h

## Purpose

`iommu.h` is the shared Intel VT-d driver contract. It defines register offsets, capability decoders, command/status bit fields, invalidation descriptor encodings, core Intel IOMMU data structures, inline table-entry helpers, and cross-file function prototypes. The implementation files in this directory use it as the common vocabulary for DMAR hardware programming and Linux IOMMU integration.

This header is not a passive declaration file: many correctness-sensitive operations, such as context entry writes, domain ID lookups, queued invalidation descriptor construction, and capability checks, are implemented as inline helpers.

## Important APIs/Data Structures

Register definitions cover VT-d MMIO blocks such as version/capability, global command/status, root table address, context command, fault status/control/logging, protected memory regions, invalidation queue, interrupt remapping table address, page request queue, MTRR, performance monitoring, and enhanced command registers.

Capability helpers decode `cap` and `ecap` register fields. Examples include supported address widths, number of domains, fault-register offsets, superpage support, write/read drain support, queued invalidation support, interrupt remapping support, scalable mode support, PASID support, PRI support, dirty-tracking support, nested translation support, snoop control, and enhanced command support.

Queued invalidation definitions include `struct qi_desc`, `struct q_inval`, descriptor type constants, queue state constants, descriptor field builders, `qi_shift(iommu)`, queue length, PASID/IOTLB/device-IOTLB invalidation granularity constants, and `QI_OPT_WAIT_DRAIN`.

Translation table structures include `struct root_entry`, `struct context_entry`, and `struct dma_pte`. Inline helpers manipulate present bits, translation type, address root, address width, domain ID, scalable-mode RID2PASID/DTE/PRE fields, DMA PTE addresses, and page-table level offsets.

Core software structures include `struct iommu_flush`, `struct iommu_domain_info`, `struct qi_batch`, `struct dmar_domain`, `struct iommu_pmu`, `struct intel_iommu`, `struct device_domain_info`, `struct dev_pasid_info`, and `struct cache_tag`.

Cross-file APIs declared here include queued invalidation functions from `dmar.c`, domain/device attach helpers from `iommu.c`, cache-tag helpers, PRQ/IOPF functions, SVM allocation, debugfs lifecycle functions, nested-domain allocation, context lookup, hardware enhanced command submission, and exported IOMMU ops/domain ops.

## Control Flow

Most control flow in the header is inline support code. Capability macros feed policy decisions in initialization, domain allocation, attach compatibility checks, debugfs, PRQ, PMU, and invalidation code.

`IOMMU_WAIT_OP()` implements the common polling loop for hardware command completion. It repeatedly reads a register through a supplied accessor until the caller's condition is true, then panics if `DMAR_OPERATION_TIMEOUT` expires.

Context-entry helpers enforce update ordering. `context_set_present()` issues a DMA write barrier before setting the present bit. `context_clear_present()` clears the present bit and then issues a DMA write barrier, leaving the caller responsible for the VT-d invalidation handshake. Other helpers update fields for fault handling, translation type, root pointer, address width, domain ID, PASID enablement, and scalable-mode flags.

Page geometry helpers translate between adjusted guest address width, page-table levels, PFN offsets, and VT-d page counts. These are used by page-table walkers, domain allocation, and debug dumping.

Queued invalidation descriptor builders encode the common descriptor types before `dmar.c` submits them. `qi_desc_iotlb()` handles IOTLB descriptors with drain bits from hardware capabilities. `qi_desc_dev_iotlb()` handles RID-based device-TLB descriptors. `qi_desc_piotlb_all()` and `qi_desc_piotlb()` encode PASID IOTLB invalidation. `qi_desc_dev_iotlb_pasid()` builds PASID-based device-TLB invalidations and warns on non-aligned addresses.

Configuration guards provide stub implementations for optional features. Debugfs hooks become no-ops without `CONFIG_INTEL_IOMMU_DEBUGFS`; SVM allocation returns `-ENODEV` without `CONFIG_INTEL_IOMMU_SVM`; Intel IOMMU capability functions and globals have disabled stubs when `CONFIG_INTEL_IOMMU` is off.

## Dependencies

The header depends on Linux types, IOVA, MMIO, IDR/IDA, MMU notifier, lists, generic IOMMU core, non-atomic 64-bit IO accessors, ACPI DMAR definitions, bitfield helpers, xarray, perf, PCI, generic page-table IOMMU, x86 IOMMU declarations, and UAPI iommufd definitions.

It also relies on symbols supplied elsewhere in the kernel tree, including `struct dmar_drhd_unit`, `struct dmar_pci_notify_info`, `struct irte`, `struct iommu_page_response`, `struct iopf_fault`, `struct iommu_user_data`, and generic page-table macros such as `PT_IOMMU_CHECK_DOMAIN()` and `IOMMU_PT_DOMAIN_OPS()`.

Implementation dependencies are split across `dmar.c`, `iommu.c`, PASID code, PRQ code, cache code, nested/SVM code, debugfs code, IRQ remapping, and PMU/performance code.

## Integration Points

`dmar.c` uses the header to program MMIO registers, allocate and submit queued invalidation descriptors, decode fault registers, and manage `struct intel_iommu` resources.

`iommu.c` uses the header for almost every hardware-facing operation: root/context entry allocation, capability decisions, domain IDs, first-stage and second-stage domain type checks, invalidation fallbacks, device feature state, reserved domains, PMU/sysfs state, and enhanced commands.

`debugfs.c` uses the table and queue structures to display root/context/PASID entries, DMA PTEs, register sets, invalidation queues, and optional interrupt-remapping entries.

Other Intel IOMMU source files use declared APIs for PASID programming, cache tag flushing, page requests, SVM, nested domains, performance monitoring, and IRQ remapping. The public `intel_iommu_ops`, `intel_fs_paging_domain_ops`, and `intel_ss_paging_domain_ops` declarations anchor generic IOMMU core integration.

## Risks

Because many hardware encodings live as macros, a bit-field error can propagate through multiple implementation files. Capability helpers are especially sensitive because they gate feature enablement and table formats.

`IOMMU_WAIT_OP()` panics on timeout. Any caller that supplies the wrong condition, wrong offset, or wrong accessor can turn a recoverable error into a system panic.

Inline context-entry setters generally OR fields into existing entries. Callers must clear entries before reprogramming or avoid setting conflicting fields, which `iommu.c` usually does with `context_clear_entry()`.

`domain_id_iommu()` assumes the domain has an xarray entry for the IOMMU and dereferences it directly. Callers must attach the domain to the IOMMU first.

Descriptor builders assume inputs have already been validated or normalized by callers. For example, `qi_desc_piotlb()` requires a pre-aligned page-selective invalidation address, and `qi_desc_dev_iotlb_pasid()` only warns for non-aligned addresses.

The core structures combine hardware state, Linux IOMMU state, debugfs pointers, PMU data, PRQ state, RCU-visible device pointers, and locks. Field lifetime and lock ownership are spread across multiple files, so structural changes have wide blast radius.

## Test/Build Signals

Build signals are broad because this header is included by most Intel IOMMU implementation files. A change should compile configurations with and without `CONFIG_INTEL_IOMMU`, `CONFIG_INTEL_IOMMU_DEBUGFS`, `CONFIG_INTEL_IOMMU_SVM`, and `CONFIG_IRQ_REMAP`.

Static checks should catch invalid prototypes, missing stubs, incorrect namespace imports, and generic page-table layout mismatches. The `PT_IOMMU_CHECK_DOMAIN()` uses provide structural validation that embedded generic page-table objects still line up with `struct iommu_domain`.

Runtime signals include successful IOMMU initialization, correct queued invalidation descriptor execution, correct page-table walking in debugfs, correct context/PASID setup for first-stage and second-stage domains, and no timeouts from `IOMMU_WAIT_OP()`.

Focused validation should exercise register-based and queued invalidation, scalable and legacy context addressing, PASID and non-PASID DMA, dirty tracking, nested translation, SVM stubs or real SVM depending on config, debugfs stubs when disabled, and enhanced-command submission on hardware that advertises support.
