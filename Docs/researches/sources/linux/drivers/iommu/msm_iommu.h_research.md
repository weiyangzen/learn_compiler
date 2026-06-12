# Research: sources/linux/drivers/iommu/msm_iommu.h

## Purpose

This header defines the shared data structures and constants for the Qualcomm MSM IOMMU driver. It describes mapping attributes, hardware context limits, IOMMU device records, master/context records, and the exported fault-handler prototype.

## Important APIs/Data Structures

- Cache and shareability constants include `MSM_IOMMU_ATTR_NON_SH`, `MSM_IOMMU_ATTR_SH`, `MSM_IOMMU_ATTR_NONCACHED`, `MSM_IOMMU_ATTR_CACHED_WB_WA`, `MSM_IOMMU_ATTR_CACHED_WB_NWA`, `MSM_IOMMU_ATTR_CACHED_WT`, and `MSM_IOMMU_CP_MASK`.
- `MAX_NUM_MIDS` limits machine IDs per context-bank master to 32.
- `IOMMU_MAX_CBS` limits context banks to 128.
- `struct msm_iommu_dev` holds MMIO base, context-bank count, device pointer, IRQ, clocks, global/domain list nodes, context list, context bitmap, and embedded `iommu_device`.
- `struct msm_iommu_ctx_dev` holds the client OF node, assigned context number, MID list, and list linkage.
- `msm_iommu_fault_handler()` is declared for context fault IRQ handling.

## Control Flow

There is no runtime control flow in the header. Its fields drive the main driver: probe fills `msm_iommu_dev`, OF translation fills `msm_iommu_ctx_dev`, attach allocates context bitmap entries, and the fault handler consumes the same device structures.

## Dependencies

The header depends on Linux interrupt, IOMMU, and clock declarations. It assumes list, bitmap, device-node, and MMIO types are available through included kernel headers and users of the header.

## Integration Points

`msm_iommu.c` includes this header for all driver-private device and context state. The structures connect device-tree parsing, hardware context-bank programming, IRQ handling, and IOMMU core registration.

## Risks

The MID array has a fixed bound, so OF translation must avoid overflow as stream IDs are appended. The `num` field is both a context-bank index and an implicit state marker in the driver, so context zero needs careful handling. The header exposes only driver-private structures, so layout changes must be coordinated with all MSM IOMMU source users.

## Test/Build Signals

Build signals are successful compilation of `msm_iommu.c` and any related MSM IOMMU code. Runtime validation comes indirectly from probe, attach, MID programming, and fault handling using these structures without memory corruption or invalid context indexes.
