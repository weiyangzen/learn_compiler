# Research: sources/linux/arch/x86/include/asm/gart.h

## Purpose
Declares x86 AMD GART IOMMU register bits, aperture-control constants, and setup entry points used to discover, configure, or disable the legacy GART-based DMA remapping path.

## Important APIs/Data Structures
- Exported or inline routines: `set_up_gart_resume`, `early_gart_iommu_check`, `gart_iommu_init`, `gart_parse_options`, `gart_iommu_hole_init`, `agp_amd64_init`
- Important macros/constants: `_ASM_X86_GART_H`, `GPTE_VALID`, `GPTE_COHERENT`, `GARTEN`, `DISGARTCPU`, `DISGARTIO`, `DISTLBWALKPRB`, `INVGART`, `GARTPTEERR`, `AMD64_GARTAPERTURECTL`, `AMD64_GARTAPERTUREBASE`, `AMD64_GARTTABLEBASE` (plus 4 more in the file)

## Control Flow
Boot and resume code parse options, probe for GART capability, initialize aperture holes, optionally enable IOMMU remapping, and restore saved state via the declarations exposed here.

## Dependencies
- Direct includes: `<asm/e820/api.h>`.
- Build signal from the file itself: approximately 113 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Bridges early boot memory-map code, AMD64 AGP/GART setup, and the x86 IOMMU initialization path.

## Risks
Legacy GART handling is highly platform-specific; wrong aperture or cache-control programming can break DMA across the whole machine.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
