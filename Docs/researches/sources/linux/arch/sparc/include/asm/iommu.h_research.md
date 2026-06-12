# Research: sources/linux/arch/sparc/include/asm/iommu.h

## Purpose
Provides the architecture dispatch wrapper for SPARC IOMMU definitions.

## Important APIs/Data Structures
- Includes `iommu_64.h` on SPARC64 and `iommu_32.h` otherwise.
- Exports no new APIs or structures itself.

## Control Flow
Compile-time selection chooses the correct IOMMU model for the target architecture.

## Dependencies
- Entirely depends on `__sparc__` and `__arch64__`.

## Integration Points
Generic SPARC code can include `<asm/iommu.h>` without caring which architecture-specific implementation is active.

## Risks
Wrapper errors would misroute consumers to the wrong hardware model. The real behavioral risk lives in the selected sub-header, not here.

## Test/Build Signals
Build signal is dual-architecture compile success. Runtime signal is inherited from the selected 32-bit or 64-bit IOMMU implementation.
