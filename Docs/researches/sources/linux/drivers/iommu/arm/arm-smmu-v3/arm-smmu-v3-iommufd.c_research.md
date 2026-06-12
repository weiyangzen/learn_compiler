# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c

## Purpose

This file implements ARM SMMUv3 iommufd support: hardware-info reporting, nested-domain allocation and attach, virtual SMMU initialization, virtual invalidation command translation, vSID-to-physical-SID mapping, and virtual event reporting.

## Important APIs/Data Structures

- `arm_smmu_hw_info()` returns `struct iommu_hw_info_arm_smmuv3` by reading IDR0-5, IIDR, and AIDR, or delegates nonstandard requests to implementation ops.
- `arm_vsmmu_alloc_domain_nested()` consumes `IOMMU_HWPT_DATA_ARM_SMMUV3` userspace STE data, validates it, and creates `struct arm_smmu_nested_domain`.
- `arm_smmu_validate_vste()` restricts userspace vSTE bits and allowed configurations: abort, bypass, or S1 translation.
- `arm_smmu_attach_dev_nested()` installs a physical STE that combines userspace virtual STE intent with the parent S2 domain.
- `arm_vsmmu_cache_invalidate()` copies userspace invalidation commands, converts VMID/vSID fields to physical VMID/SID, batches them, and issues them to the command queue.
- `arm_smmu_get_viommu_size()` and `arm_vsmmu_init()` gate and initialize vSMMU support.
- `arm_vmaster_report_event()` rewrites event SID to vSID and reports it through iommufd.

## Control Flow

Nested-domain allocation copies a virtual STE from userspace, validates reserved bits and supported configurations, records whether S1 translation requested ATS, and stores sanitized STE qwords. Nested attach ensures the nested domain and device belong to the same physical SMMU, rejects existing SSID use, prepares normal attach state under the ASID lock, creates a physical nested/bypass/abort STE, installs it for the device, and commits attach state.

Virtual invalidation starts by copying an array of raw little-endian commands. Each command is converted to CPU-endian internal command format. TLBI commands get the vSMMU VMID enforced, ATC/CFGI commands translate vSID to physical SID using iommufd vdev mappings, and unsupported opcodes fail with `-EIO`. Commands are issued in command-queue batches, and the user array's `entry_num` is updated to the number processed.

vSMMU initialization verifies the parent S2 domain belongs to the same SMMU, records the SMMU, S2 parent, and VMID, assigns generic ARM SMMUv3 vIOMMU ops for the standard type, or delegates implementation-specific initialization.

## Dependencies

The file depends on `uapi/linux/iommufd.h` and `arm-smmu-v3.h`. It uses SMMUv3 stream table, context descriptor, command queue, event queue, attach-state, feature, and implementation ops definitions from the local driver.

## Integration Points

Kconfig and the local Makefile include this file under `CONFIG_ARM_SMMU_V3_IOMMUFD`. Core SMMUv3 code calls the exported helper hooks for hardware info, vIOMMU sizing/init, nested attach preparation/commit, vmaster cleanup, and event reporting. iommufd provides vdev lookup, nested user data copying, invalidation arrays, and virtual event queues.

## Risks

Validation of userspace STEs is a security boundary; allowing reserved bits or unsupported CFG/EATS states could expose hardware behavior not modeled by the driver. ATS coherency is delegated to the VM when the virtual STE requests it, so incorrect `enable_ats` handling can leave device ATC entries stale. vSID translation currently assumes iommufd PCI devices have one physical SID. Invalidations are always issued on the main command queue, and comments note room for batching/type grouping improvements.

## Test/Build Signals

Build requires `CONFIG_ARM_SMMU_V3_IOMMUFD` and iommufd UAPI definitions. Runtime validation includes hardware-info queries, vSMMU size gating on nesting/coherency features, nested domains for abort/bypass/S1 translation vSTEs, attach failure on cross-SMMU devices or SSID conflicts, invalidation arrays with TLBI/ATC/CFGI opcodes, vSID lookup failures returning `-EIO`, and virtual event delivery with rewritten SIDs.
