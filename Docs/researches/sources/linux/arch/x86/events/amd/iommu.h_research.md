# Research: sources/linux/arch/x86/events/amd/iommu.h

## Purpose
Defines the AMD IOMMU perf-counter register indexes and architectural maximums used by the IOMMU PMU backend.

## Important APIs/Data Structures
The header exports register offsets such as `IOMMU_PC_COUNTER_REG`, `IOMMU_PC_COUNTER_SRC_REG`, `IOMMU_PC_PASID_MATCH_REG`, `IOMMU_PC_DOMID_MATCH_REG`, `IOMMU_PC_DEVID_MATCH_REG`, and `IOMMU_PC_COUNTER_REPORT_REG`, plus maxima `PC_MAX_SPEC_BNKS` and `PC_MAX_SPEC_CNTRS`.

## Control Flow
There is no runtime logic; this is a constant-definition header.

## Dependencies
Consumed by `amd/iommu.c` and by lower-level IOMMU PMU helpers that need a shared register index vocabulary.

## Integration Points
This header is the small contract layer between the AMD IOMMU perf PMU implementation and the register-access helpers in the IOMMU subsystem.

## Risks
Incorrect offsets here would redirect every IOMMU PMU read or write to the wrong MMIO register. Because these are shared constants, one mistake would break all event types at once.

## Test/Build Signals
Build signals are successful compilation of the IOMMU PMU backend. Runtime signals are indirect: correct event programming and counting in `amd_iommu_*` PMUs imply these offsets match the hardware contract.
