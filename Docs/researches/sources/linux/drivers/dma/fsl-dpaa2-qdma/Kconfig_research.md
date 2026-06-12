# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/Kconfig

## Purpose
This Kconfig entry exposes the DPAA2 qDMA driver as a selectable kernel option. It declares the hardware and subsystem prerequisites needed for the driver sources in this directory to build and register as a DMAEngine implementation on NXP DPAA2 systems.

## Important APIs/Data Structures
- `menuconfig FSL_DPAA2_QDMA` is the exported configuration symbol.
- `depends on ARM64` limits the option to the architecture expected by the current implementation.
- `depends on FSL_MC_BUS && FSL_MC_DPIO` ties the driver to the Management Complex bus and DPIO notification infrastructure it uses at runtime.
- `select DMA_ENGINE` and `select DMA_VIRTUAL_CHANNELS` ensure the DMAEngine core and virt-dma helper layer are enabled.

## Control Flow
This file affects build-time control flow rather than runtime control flow:
1. If the platform, MC bus, and DPIO support are available, the user can enable `CONFIG_FSL_DPAA2_QDMA`.
2. Enabling the symbol causes the Makefile in the same directory to compile and link the driver objects.
3. The resulting module or built-in driver then provides the runtime probe path in `dpaa2-qdma.c`.

## Dependencies
- ARM64 architecture support.
- NXP Management Complex bus support (`FSL_MC_BUS`).
- DPAA2 I/O notification support (`FSL_MC_DPIO`).
- DMAEngine core and virtual-channel helpers, selected automatically.

## Integration Points
- Integrates directly with `fsl-dpaa2-qdma/Makefile`, which keys object inclusion on `CONFIG_FSL_DPAA2_QDMA`.
- Indirectly gates the availability of `dpaa2-qdma.c`, `dpaa2-qdma.h`, `dpdmai.c`, and `dpdmai.h`.

## Risks
- The `ARM64` dependency is a strong policy choice; if the hardware or supporting abstractions ever become available on other architectures, this Kconfig entry would prevent build coverage there.
- `select DMA_ENGINE` and `select DMA_VIRTUAL_CHANNELS` make sense for the current driver but also mean configuration errors can manifest as hidden subsystem enablement rather than explicit user choices.

## Test/Build Signals
- The primary build signal is whether `CONFIG_FSL_DPAA2_QDMA` becomes visible and selectable in a compatible configuration.
- Successful build of the directory objects after enabling the symbol confirms that the dependency graph is coherent.
