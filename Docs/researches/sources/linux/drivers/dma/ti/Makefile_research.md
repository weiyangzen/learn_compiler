# Research: sources/linux/drivers/dma/ti/Makefile

## Purpose
This file maps TI DMA-related Kconfig symbols to object files and defines the composite object for the K3 PSI-L endpoint configuration library.

## Important APIs/Data Structures
- `obj-$(CONFIG_TI_CPPI41) += cppi41.o`
- `obj-$(CONFIG_TI_EDMA) += edma.o`
- `obj-$(CONFIG_DMA_OMAP) += omap-dma.o`
- `obj-$(CONFIG_TI_K3_UDMA) += k3-udma.o`
- `obj-$(CONFIG_TI_K3_UDMA_GLUE_LAYER) += k3-udma-glue.o`
- `k3-psil-lib-objs := ...`: aggregates the core PSI-L implementation with SoC-specific endpoint map files.
- `obj-$(CONFIG_TI_K3_PSIL) += k3-psil-lib.o`
- `obj-$(CONFIG_TI_DMA_CROSSBAR) += dma-crossbar.o`

## Control Flow
- During kernel build, Kbuild expands the `obj-*` lines based on resolved Kconfig symbols.
- When `CONFIG_TI_K3_PSIL` is enabled, Kbuild first links the listed `k3-psil-*.o` files into `k3-psil-lib.o`, then links that composite object into the directory build.

## Dependencies
- Entirely dependent on the Kconfig symbols declared in [sources/linux/drivers/dma/ti/Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/ti/Kconfig).
- Assumes all listed source files compile cleanly and export the symbols referenced by the composite library.

## Integration Points
- This is the build-time glue that makes `psil_get_ep_config()` available when K3 UDMA support is selected.
- It also ensures the DMA crossbar helper is built only when indirectly selected by EDMA or OMAP DMA support.

## Risks
- Missing a SoC-specific PSI-L map file here would build the library without that SoC’s exported `psil_ep_map`, causing runtime matching failures in `k3-psil.c`.
- Adding files in Kconfig without updating this Makefile, or vice versa, would create dead configuration paths or unresolved references.

## Test/Build Signals
- Successful object generation for `k3-psil-lib.o` confirms the composite library is wired correctly.
- Link failures here usually indicate missing symbols or Kconfig/Makefile drift rather than runtime logic bugs.

