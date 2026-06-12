# Research: sources/linux/drivers/media/platform/aspeed/Kconfig

## Purpose
This Kconfig fragment defines the Aspeed media platform driver option for AST2400/AST2500 video engine capture/compression support.

## Important APIs/Data Structures
- `comment "Aspeed media platform drivers"` labels the menu section.
- `config VIDEO_ASPEED` is a tristate option named "Aspeed AST2400 and AST2500 Video Engine driver".
- Dependencies require `ARCH_ASPEED || COMPILE_TEST`, `V4L_PLATFORM_DRIVERS`, and `VIDEO_DEV`.
- It selects `VIDEOBUF2_DMA_CONTIG`.

## Control Flow
When configuration is parsed, the option appears for Aspeed platforms or compile-test builds with V4L2 platform/video-device support. Enabling it drives the Aspeed Makefile to build `aspeed-video.o`.

## Dependencies
The option depends on V4L2 platform driver support and video-device core support. DMA-contiguous videobuf2 support is selected because the capture engine uses DMA-backed buffers.

## Integration Points
- Feeds `obj-$(CONFIG_VIDEO_ASPEED)` in the Aspeed Makefile.
- Belongs to the Linux media platform driver hierarchy under the Aspeed vendor directory.

## Risks
- The help text names AST2400 and AST2500 only; newer SoC support would need Kconfig/help updates if implemented.
- The source file `aspeed-video.c` is not part of this work item, so behavior beyond build selection is intentionally not analyzed here.

## Test/Build Signals
No build was run for this report. Kconfig parsing and `make M=drivers/media/platform/aspeed CONFIG_VIDEO_ASPEED=m` are the direct build signals.
