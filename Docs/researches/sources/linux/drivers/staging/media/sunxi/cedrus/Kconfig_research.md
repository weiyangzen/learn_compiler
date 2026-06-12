# Research: sources/linux/drivers/staging/media/sunxi/cedrus/Kconfig

## Purpose
This Kconfig file declares the Allwinner Cedrus VPU staging decoder driver option.

## Important APIs/Data Structures
- `config VIDEO_SUNXI_CEDRUS` is a tristate option named "Allwinner Cedrus VPU driver".
- Dependencies include `VIDEO_DEV`, `RESET_CONTROLLER`, `HAS_DMA`, and `OF`.
- It selects `MEDIA_CONTROLLER`, `SUNXI_SRAM`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_MEM2MEM_DEV`.

## Control Flow
Selecting the option as built-in or module causes Kbuild to compile the Cedrus object list. As a module, the output is documented as `sunxi-cedrus`.

## Dependencies
The dependencies reflect the platform-device, reset, DMA, device-tree, media-controller, SRAM, vb2 DMA-contig, and V4L2 mem2mem APIs used by the implementation files.

## Integration Points
The option is sourced by the parent Sunxi Kconfig and consumed by both the parent and Cedrus Makefiles.

## Risks
Missing selects would lead to build failures in common configurations. Overbroad enablement could expose a staging stateless decoder on unsupported non-DT systems.

## Test/Build Signals
Configuration should allow `m` or `y` only when dependencies are met. A module build should produce `sunxi-cedrus.ko` and include media-controller/request support.
