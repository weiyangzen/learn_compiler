# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h

## Purpose

This header is the shared contract for the Arm SMMUv3 driver family. It defines the architectural MMIO register offsets, bitfields, queue formats, stream table entries, context descriptors, command/event/PRI encodings, core driver data structures, implementation hook table, and cross-file function declarations used by the SMMUv3 core, SVA/iommufd code, and Tegra241 CMDQV support.

## Important APIs/Data Structures

- Register and field macros cover IDR, CR, GERROR, IRQ, stream table, command queue, event queue, PRI queue, MSI, and memory attribute programming.
- `struct arm_smmu_ste`, `struct arm_smmu_cd`, `struct arm_smmu_strtab_*`, and `struct arm_smmu_cdtab_*` describe the hardware stream-table and context-descriptor memory formats.
- `struct arm_smmu_cmdq_ent`, `struct arm_smmu_cmdq`, `struct arm_smmu_queue`, and `struct arm_smmu_cmdq_batch` model command queue entries, low-level queue state, valid maps, ownership locks, and batching.
- `struct arm_smmu_invs` and `struct arm_smmu_inv` define the RCU-protected per-domain invalidation set used to fan out ASID, VMID, and ATS invalidations across attached masters.
- `struct arm_smmu_device`, `struct arm_smmu_master`, `struct arm_smmu_domain`, and `struct arm_smmu_master_domain` are the primary device, endpoint, translation-domain, and attached-device bookkeeping structures.
- `struct arm_smmu_impl_ops` is the implementation extension point for reset/remove callbacks, secondary command queues, custom hardware info, viommu sizing, and virtual SMMU initialization.

## Control Flow

- The header does not execute control flow directly, but it shapes the core driver's flow by defining which fields are populated during probe, reset, attach, invalidation, and teardown.
- Queue macros such as `Q_IDX`, `Q_WRP`, `Q_OVF`, and `Q_ENT` are used by the core queue algorithms to calculate producer/consumer positions and entry addresses.
- Stream and context descriptor helpers calculate L1/L2 indices for two-level stream tables and CD tables, enabling lazy allocation in the C implementation.
- Feature and option bit definitions drive hardware probing decisions, reset programming, command queue behavior, ATS/PASID policy, dirty tracking, nesting, and implementation-specific paths.
- Config-guarded declarations select real or stub SVA, Tegra CMDQV, and iommufd integration points, allowing the core file to compile across multiple kernel configurations.

## Dependencies

- The header includes kernel bitfield, IOMMU, iommufd, kernel, mmzone, and size definitions.
- The exported declarations are consumed by `arm-smmu-v3.c` and `tegra241-cmdqv.c` in this work item.
- Optional sections depend on `CONFIG_ARM_SMMU_V3_SVA`, `CONFIG_TEGRA241_CMDQV`, `CONFIG_ARM_SMMU_V3_IOMMUFD`, and `CONFIG_KUNIT`.
- Types from the IOMMU and iommufd subsystems appear in function signatures, including `iommu_domain`, `iommu_user_data`, `iommufd_viommu`, and `iommufd_hw_queue`.

## Integration Points

- SMMUv3 core code uses the register macros to program hardware and decode queue entries.
- Implementation-specific code plugs into `arm_smmu_impl_ops`; Tegra241 CMDQV uses this to provide secondary command queues, implementation reset/remove, hardware info, and user VINTF setup.
- KUnit tests can call selected functions declared under `IS_ENABLED(CONFIG_KUNIT)`, including entry-writing helpers and invalidation-array manipulation helpers.
- SVA and iommufd code integrate through declarations for SVA domain allocation, notifier synchronization, hardware info, viommu sizing/init, nested-domain allocation, vmaster attach, event reporting, and cache invalidation.

## Risks

- Many macros encode architectural bit layouts. A bad mask or shift affects hardware descriptors, queue entries, or MMIO programming globally.
- Structure fields are shared across multiple compilation units and lock domains. Misunderstanding comments around `build_invs`, `cd_table`, `vmaster`, `invs`, and device lists can introduce ordering or lifetime bugs.
- Queue sizing depends on `Q_MAX_SZ_SHIFT`, DMA alignment, and `CMDQ_BATCH_ENTRIES`; changes can invalidate assumptions in the command queue algorithm.
- Config stubs must exactly match real function signatures. Mismatched stubs would compile in some configurations but fail or misbehave in others.
- Nested translation, viommu, and ATS state share structures with regular DMA translation. Extensions must preserve invariants needed by the base attach and invalidation flows.

## Test/Build Signals

- Build signal: all users of the header should compile across combinations of SVA, CMDQV, IOMMUFD, PCI ATS/PRI, and KUnit options.
- Static signal: `static_assert()` checks in the C file depend on the STE and CD sizes defined here remaining eight qwords.
- KUnit signal: test builds should resolve the KUnit-visible declarations and validate entry update and invalidation-array behavior.
- Runtime signal: descriptor and queue macros are indirectly validated by successful SMMU reset, command queue operation, event decoding, domain attach, and invalidation.
