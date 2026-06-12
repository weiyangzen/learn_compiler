# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN8I_ROTATE`, the Allwinner DE2 rotation memory-to-memory V4L2 driver.

## Important APIs/Data Structures
The symbol selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`, matching the driver's DMA-contiguous queueing and mem2mem scheduling.

## Control Flow
The tristate controls whether the `sun8i-rotate` composite object is built. It is visible when V4L2 mem2mem/video support, Sunxi or compile-test, clocks, reset, OF, and PM are available.

## Dependencies
Dependencies are `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, `ARCH_SUNXI || COMPILE_TEST`, `COMMON_CLK`, `RESET_CONTROLLER`, `OF`, and `PM`.

## Integration Points
It enables a DE2 rotation unit driver that exposes V4L2 mem2mem queues and controls for horizontal flip, vertical flip, and rotation.

## Risks
Compile-test selection does not validate DE2 hardware behavior. Runtime depends on a compatible `allwinner,sun8i-a83t-de2-rotate` platform node and working clocks/reset/IRQ.

## Test/Build Signals
Build signals are successful compile of `sun8i_rotate.o` and `sun8i_formats.o`. Runtime signals are platform probe and video-device registration.
