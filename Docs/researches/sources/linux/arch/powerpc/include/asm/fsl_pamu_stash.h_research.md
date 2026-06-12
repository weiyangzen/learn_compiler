# Research: sources/linux/arch/powerpc/include/asm/fsl_pamu_stash.h

## Purpose
Declares the minimal interface for configuring Freescale PAMU cache stashing. It lets IOMMU-domain code request a specific CPU's L1 cache as the stash target.

## Important APIs/Data Structures
- `enum pamu_stash_target` enumerates stashable cache levels.
- `fsl_pamu_configure_l1_stash(struct iommu_domain *domain, u32 cpu)` is the exposed configuration entry point.

## Control Flow
- Callers provide an `iommu_domain` and CPU identifier.
- The real stash programming is out of line; this header only fixes the call signature and target constants.

## Dependencies
- Forward-declares `struct iommu_domain`, so it integrates with the Linux IOMMU API without pulling in full headers.

## Integration Points
- PAMU/IOMMU drivers and DMA-heavy device setup code use this to steer stashed traffic toward a CPU.

## Risks
- Cache stash configuration is platform-specific and performance-sensitive; wrong CPU selection can hurt locality or correctness.
- The header exposes only L1 configuration, so callers must understand broader PAMU policy elsewhere.

## Test/Build Signals
- Build-time coverage is limited to PAMU-enabled configurations.
- Runtime validation is typically indirect through DMA performance and correctness on PAMU-backed systems.
