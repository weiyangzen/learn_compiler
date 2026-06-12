# Research: sources/linux/arch/powerpc/sysdev/dart.h

## Purpose
Defines Apple/IBM DART IOMMU register offsets, control bits, mapping entry format, and helper macros used by the DART implementation.

## Important APIs/Data Structures
Contains register offsets for U3 and U4 variants (`DART_CNTL`, `DART_BASE_U4`, `DART_SIZE_U4`, exception/tag offsets), control-bit masks for each generation, table entry bits (`DARTMAP_VALID`, `DARTMAP_RPNMASK`), page-size constants, and MMIO helper macros `DART_REG`, `DART_IN`, and `DART_OUT`.

## Control Flow
No runtime logic. The constants and macros parameterize the control flow in `dart_iommu.c`.

## Dependencies
Assumes a global `dart` MMIO base pointer in the including C file and standard endian MMIO helpers.

## Integration Points
Included by `dart_iommu.c` to drive low-level programming of U3/U4 DART hardware.

## Risks
Register and bit definitions are hardware ABI. Any incorrect value can break DMA translation, invalidation, or bypass support system-wide.

## Test/Build Signals
Build success is straightforward; runtime validation happens indirectly through the DART initialization and DMA mapping code using these constants correctly.
