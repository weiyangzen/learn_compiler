# Research: sources/linux/arch/sh/drivers/dma/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/drivers/dma/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `obj-$(CONFIG_SH_DMA_API)`, `obj-$(CONFIG_PVR2_DMA)`, `obj-$(CONFIG_G2_DMA)`, `obj-$(CONFIG_SH_DMABRG)`.
- Referenced build targets or objects: `dma-sh.o`, `dma-api.o`, `dma-sysfs.o`, `dma-pvr2.o`, `dma-g2.o`, `dmabrg.o`.
- Configuration gates: `CONFIG_SH_DMA_API`, `CONFIG_PVR2_DMA`, `CONFIG_G2_DMA`, `CONFIG_SH_DMABRG`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `dma-sh.o`, `dma-api.o`, `dma-sysfs.o`, `dma-pvr2.o`, `dma-g2.o`, `dmabrg.o`.
- Build-time config dependencies: `CONFIG_SH_DMA_API`, `CONFIG_PVR2_DMA`, `CONFIG_G2_DMA`, `CONFIG_SH_DMABRG`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
