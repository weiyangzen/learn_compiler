# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/tegra241-cmdqv.c

## Purpose

This file implements NVIDIA Tegra241/Tegra264 CMDQ-V support for the Arm SMMUv3 driver. CMDQ-V provides multiple virtual command queues and virtual interfaces so the SMMUv3 core can offload eligible commands to secondary queues and iommufd users can create virtual SMMU interfaces with hardware queues and virtual stream-ID mappings.

## Important APIs/Data Structures

- `struct tegra241_cmdqv` wraps `struct arm_smmu_device` and adds CMDQ-V MMIO state, IRQ, hardware capacity fields, a VINTF ID allocator, and a VINTF pointer array.
- `struct tegra241_vintf` embeds `struct arm_vsmmu` and represents a hardware virtual interface. It tracks index, ownership, logical VCMDQs, user allocation lock, MMIO base, mmap offset, and SID mapping allocator.
- `struct tegra241_vcmdq` embeds `struct iommufd_hw_queue` and contains global/local queue IDs, enable state, parent pointers, dependency on previous LVCMDQ, a private `arm_smmu_cmdq`, and page0/page1 MMIO windows.
- `struct tegra241_vintf_sid` embeds `struct iommufd_vdevice` and maps a user-visible virtual SID to a physical stream ID in VINTF SID_MATCH/SID_REPLACE registers.
- `tegra241_cmdqv_impl_ops` is the bridge into the SMMUv3 core: secondary command queue selection, implementation reset/remove, custom hardware info, viommu sizing, and user VINTF initialization.
- Module/debug controls `disable_cmdqv` and `bypass_vcmdq` allow disabling the hardware path or bypassing VCMDQ selection for comparison and debugging.

## Control Flow

- `tegra241_cmdqv_probe()` is called by the SMMUv3 core when firmware identified a companion CMDQV device. It locates MMIO and IRQ resources, calls `__tegra241_cmdqv_probe()`, or clears the option and falls back to the standard SMMU command queue.
- `__tegra241_cmdqv_probe()` maps the CMDQV registers, honors `disable_cmdqv`, reallocates the SMMU object into `tegra241_cmdqv`, requests the IRQ, reads hardware capacity from `CMDQV_PARAM`, allocates VINTF storage and IDA state, optionally creates debugfs, and exposes init-only implementation ops.
- During SMMUv3 structure initialization, `tegra241_cmdqv_init_structures()` creates kernel-owned VINTF0 and preallocates one logical VCMDQ per local slot. It then installs the full implementation ops.
- During SMMUv3 reset, `tegra241_cmdqv_hw_reset()` toggles CMDQV enable, assigns global VCMDQs to VINTF/LVCMDQ slots, and initializes VINTF0 as hypervisor-owned for in-kernel secondary command queue use.
- `tegra241_cmdqv_get_cmdq()` selects a VINTF0 LVCMDQ based on CPU ID when the queue is enabled, the bypass flag is clear, and the command is supported by that queue. Unsupported commands fall back to the base SMMU CMDQ.
- User VINTF flow starts in `tegra241_cmdqv_init_vintf_user()`: it validates user data, allocates a non-hypervisor VINTF, initializes hardware, allocates an mmap window for VINTF page0, returns mmap metadata, initializes SID and LVCMDQ controls, and installs `tegra241_cmdqv_viommu_ops`.
- User hardware queues are created by `tegra241_vintf_alloc_lvcmdq_user()`, which validates queue type, slot order, length, physical alignment, dependency ordering, maps the global VCMDQ, programs the queue base, and sets a destroy callback.
- The IRQ handler logs error maps, repairs kernel VINTF0 queues by calling `__arm_smmu_cmdq_skip_err()`, and reports user VINTF errors through iommufd viommu event queues.

## Dependencies

- This file depends on the SMMUv3 header for queue formats, command encodings, implementation hooks, `arm_vsmmu`, and shared helpers such as `arm_smmu_init_one_queue()`, `arm_smmu_cmdq_init()`, `arm_smmu_cmdq_issue_cmdlist()`, and `__arm_smmu_cmdq_skip_err()`.
- Kernel dependencies include platform devices, IRQs, DMA mapping, debugfs, iopoll, IOMMU, iommufd, and uapi iommufd structures.
- It is built only when `CONFIG_TEGRA241_CMDQV` enables the real `tegra241_cmdqv_probe()` path declared in the header.
- User-space integration depends on iommufd viommu, vdevice, hardware queue, mmap, and event-reporting APIs.

## Integration Points

- The SMMUv3 core discovers CMDQV through DT `nvidia,cmdqv` or ACPI `NVDA200C`, stores `impl_dev`, sets `ARM_SMMU_OPT_TEGRA241_CMDQV`, and calls this file's probe hook.
- Secondary command queues integrate through `arm_smmu_impl_ops.get_secondary_cmdq`; the SMMUv3 core asks for a queue before issuing command lists or batches.
- Implementation reset/remove are invoked by the SMMUv3 core during device reset and devres teardown.
- iommufd integration exposes Tegra-specific hardware info, virtual interface creation, nested domain allocation via shared Arm vSMMU code, cache invalidation fallback, virtual SID mapping, and physical hardware queue allocation.
- Debugfs exposes `bypass_vcmdq` under the IOMMU debugfs tree when debugfs is enabled.

## Risks

- Hardware enable/disable and mapping order is strict: LVCMDQs must be mapped ascending and unmapped descending, and user queue dependencies are used to enforce destruction order.
- Guest-owned VCMDQs support only a restricted command subset. Sending unsupported commands to them would break invalidation semantics, so `supports_cmd` filtering is essential.
- User-provided queue physical addresses and lengths must remain power-of-two, aligned, and within hardware limits; validation mistakes could program invalid host physical addresses.
- Error handling differs for VINTF0 and user VINTFs. Kernel queues are repaired directly, while user queues receive events. Missing an error map could leave a command queue wedged.
- The implementation replaces the base SMMU allocation with a larger object and owns a companion `impl_dev` reference. Fallback and remove paths must balance IRQs, mappings, VINTFs, IDAs, and device references.
- `raw_smp_processor_id()`-based queue selection is a simple load-spreading policy; hotplug, affinity, or uneven CPU load could affect performance but should not affect correctness.

## Test/Build Signals

- Build signal: this file must compile with `CONFIG_TEGRA241_CMDQV` and resolve SMMUv3 core helper exports plus iommufd UAPI structures.
- Probe signal: logs should show companion CMDQV discovery from the SMMUv3 core and no fallback message unless disabled or probe fails.
- Reset signal: CMDQV, VINTF0, and each preallocated LVCMDQ should enable without polling timeouts or GERROR mismatches.
- Runtime signal: secondary queue use should avoid `CMD_SYNC timeout`, `unexpected error reported`, and `uncleared error detected` messages.
- User API signal: Tegra CMDQV hardware info, VINTF mmap metadata, virtual SID allocation, and hardware queue allocation should succeed only for valid Tegra-specific iommufd object types and aligned queue memory.
