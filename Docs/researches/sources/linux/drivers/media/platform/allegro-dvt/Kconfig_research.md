# Research: sources/linux/drivers/media/platform/allegro-dvt/Kconfig

## Purpose
This Kconfig fragment exposes the Allegro DVT encoder IP driver as `VIDEO_ALLEGRO_DVT`. The driver targets the Allegro AL5E/VCU encoder core found on Xilinx ZynqMP EV-family systems and may also be built under `COMPILE_TEST`.

## Important APIs/Data Structures
The central symbol is `VIDEO_ALLEGRO_DVT`, declared as a tristate. It selects `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, and `REGMAP_MMIO`, which match the driver's memory-to-memory V4L2 queues, contiguous DMA buffers, and MMIO/SRAM register maps.

## Control Flow
The option is only visible when `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and either `ARCH_ZYNQMP` or `COMPILE_TEST` are available. If selected as a module, Kbuild emits a module named `allegro`.

## Dependencies
The dependency chain requires the top-level media platform and V4L memory-to-memory categories. Runtime operation also depends on device-tree resources and firmware files, but those are not encoded here beyond the architecture/compile-test gate.

## Integration Points
This file is sourced by `drivers/media/platform/Kconfig`. Its symbol is consumed by `drivers/media/platform/allegro-dvt/Makefile`, which links `allegro-core.o`, `allegro-mail.o`, and the NAL helper objects into `allegro.o`.

## Risks
The Kconfig selects are necessary for successful compilation; dropping one can create unresolved references to V4L2 mem2mem, vb2 DMA-contig, or regmap MMIO APIs. The `COMPILE_TEST` path broadens build coverage but does not imply firmware or hardware availability.

## Test/Build Signals
With dependencies met, `CONFIG_VIDEO_ALLEGRO_DVT=y` or `m` should compile the entire Allegro DVT object set. The expected module name is `allegro`, and build failures would likely point to missing media, vb2, or regmap dependencies.
