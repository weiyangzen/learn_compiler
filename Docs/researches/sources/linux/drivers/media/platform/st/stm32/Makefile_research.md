# Research: sources/linux/drivers/media/platform/st/stm32/Makefile

## Purpose
This Makefile maps the STM32 media Kconfig symbols to compiled objects and subdirectories. It defines the object composition for the DMA2D mem2mem module and delegates DCMIPP composition to its own subdirectory Makefile.

## Important APIs and Data Structures
- `obj-$(CONFIG_VIDEO_STM32_CSI) += stm32-csi.o` builds the CSI subdevice driver.
- `obj-$(CONFIG_VIDEO_STM32_DCMI) += stm32-dcmi.o` builds the DCMI capture driver.
- `obj-$(CONFIG_VIDEO_STM32_DCMIPP) += stm32-dcmipp/` descends into the DCMIPP directory.
- `stm32-dma2d-objs := dma2d/dma2d.o dma2d/dma2d-hw.o` composes the DMA2D module from frontend and hardware-register files.
- `obj-$(CONFIG_VIDEO_STM32_DMA2D) += stm32-dma2d.o` builds the linked DMA2D module object.

## Control Flow
Kernel kbuild evaluates the `obj-*` variables based on configured symbols. Single-object drivers are compiled directly. DMA2D is linked from two object files into `stm32-dma2d.o`. DCMIPP enters a nested Makefile that links its entity files into `stm32-dcmipp.o`.

## Dependencies
This file depends on the Kconfig symbols declared in `sources/linux/drivers/media/platform/st/stm32/Kconfig` and on the source files referenced by the object lists. It relies on standard kernel kbuild object aggregation semantics.

## Integration Points
The file is the build bridge between STM32 media configuration and the C implementation files in this work item. It ensures `dma2d.c` can call low-level functions implemented in `dma2d-hw.c`, and that DCMIPP uses its subdirectory build recipe.

## Risks
Object-list drift is the main risk: adding a C file without updating the relevant `*-objs` variable causes unresolved symbols, while stale object names cause build failure. DMA2D depends on both high-level and hardware files being linked together; either file alone is incomplete.

## Test and Build Signals
Kernel build logs should show `stm32-csi.o`, `stm32-dcmi.o`, `stm32-dma2d.o`, and the `stm32-dcmipp/` subdir only when their matching Kconfig symbols are enabled. A successful `CONFIG_VIDEO_STM32_DMA2D=m` build verifies `dma2d/dma2d.o` and `dma2d/dma2d-hw.o` link into one module object.
