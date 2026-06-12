# Research: sources/linux/drivers/media/platform/sunxi/sun8i-di/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN8I_DEINTERLACE`, the Allwinner deinterlace and scaling memory-to-memory V4L2 driver.

## Important APIs/Data Structures
The symbol selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`, matching the driver's contiguous DMA queueing and mem2mem scheduler usage.

## Control Flow
The tristate controls whether `sun8i-di.o` is built. The option appears when V4L2 mem2mem/video support, Sunxi or compile-test, clocks, reset, OF, and PM are available.

## Dependencies
Dependencies are `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, `ARCH_SUNXI || COMPILE_TEST`, `COMMON_CLK`, `RESET_CONTROLLER`, `OF`, and `PM`.

## Integration Points
The driver exposes a `/dev/video*` mem2mem device for deinterlacing NV12/NV21 input into progressive output, using vb2 DMA-contig queues.

## Risks
The Kconfig option enables compile-time coverage but runtime requires the H3-style deinterlace block, IRQ, clocks, reset, and DMA-capable memory.

## Test/Build Signals
Build signals are successful compile of `sun8i-di.o` with V4L2 mem2mem helpers. Runtime signals are module/platform probe and video-node registration.
