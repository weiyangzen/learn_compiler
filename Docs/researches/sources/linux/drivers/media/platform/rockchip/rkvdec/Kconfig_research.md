# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/Kconfig

## Purpose

This Kconfig file declares the build-time configuration symbol for the Rockchip Video Decoder driver. It lets kernel builders enable the decoder driver as built-in, module, or disabled, and records the media/V4L2 dependencies and selected helper subsystems needed by the driver.

## Important APIs/Data Structures

- `config VIDEO_ROCKCHIP_VDEC` is a tristate symbol named "Rockchip Video Decoder driver".
- The symbol depends on `ARCH_ROCKCHIP || COMPILE_TEST`, allowing normal Rockchip builds and compile-test coverage on other architectures.
- It depends on `VIDEO_DEV`, ensuring V4L2 video-device infrastructure is available.
- It selects `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `V4L2_H264`, and `V4L2_VP9`.
- The help text identifies the hardware as Rockchip Video Decoder IP and states that the module name is `rockchip-vdec`.

## Control Flow

There is no runtime control flow. During kernel configuration, choosing `VIDEO_ROCKCHIP_VDEC` causes Kconfig to enforce dependencies and select helper symbols. The resulting `CONFIG_VIDEO_ROCKCHIP_VDEC` value controls Makefile compilation of the rkvdec object.

## Dependencies

- Architecture or compile-test gate: `ARCH_ROCKCHIP || COMPILE_TEST`.
- V4L2 video-device core: `VIDEO_DEV`.
- Selected media and buffer subsystems: media controller, VB2 contiguous DMA memory, VB2 vmalloc memory, memory-to-memory device framework.
- Selected codec controls/helpers: H.264 and VP9 V4L2 support.

## Integration Points

- The paired `Makefile` uses `CONFIG_VIDEO_ROCKCHIP_VDEC` to build `rockchip-vdec.o`.
- Kernel configuration UIs display the prompt and help text to users.
- The selected symbols ensure driver source files can use media-controller graph APIs, mem2mem helpers, VB2 allocators, and codec-specific V4L2 control definitions.

## Risks

- Missing `select` entries would surface as build failures or disabled code paths in the decoder sources.
- Over-broad `select` usage can force subsystems on even when a platform does not otherwise need them.
- Codec support is explicit for H.264 and VP9 here; adding source files or controls for another codec requires a matching Kconfig update.
- The module name in help text should stay aligned with the Makefile target.

## Test/Build Signals

- `CONFIG_VIDEO_ROCKCHIP_VDEC=m` should produce the `rockchip-vdec` module.
- `CONFIG_VIDEO_ROCKCHIP_VDEC=y` should link the decoder driver into the kernel image.
- `COMPILE_TEST=y` on a non-Rockchip architecture should allow build coverage when `VIDEO_DEV` is available.
- Configuration checks should show the selected media, VB2, mem2mem, H.264, and VP9 symbols enabled when this driver is selected.
