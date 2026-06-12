# Research: sources/linux/arch/x86/include/asm/iommu.h

## Purpose
Declares global x86 IOMMU policy flags, SWIOTLB enablement, the DMAR timeout constant, and the firmware sanity check for ACPI RMRR regions.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_IOMMU_H`, `x86_swiotlb_enable`, `DMAR_OPERATION_TIMEOUT`

## Control Flow
Boot code inspects the exported policy flags, may enable SWIOTLB, and calls `arch_rmrr_sanity_check()` to verify a reserved-memory range is actually covered by reserved/NVS e820 entries.

## Dependencies
- Direct includes: `<linux/acpi.h>`, `<asm/e820/api.h>`.
- Build signal from the file itself: approximately 40 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Feeds the x86 IOMMU bring-up path, DMAR validation, and software-IOMMU policy decisions during boot.

## Risks
RMRR validation and IOMMU policy sit early in boot and touch firmware trust boundaries. Wrong checks either reject usable hardware or allow broken firmware tables to proceed.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
