# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_reg.h

## Purpose
This header defines the sun6i CSI register map, bit fields, and hardware format constants used by the core, bridge, and capture code.

## Important APIs/Data Structures
Important macro groups include global enable/config/capture registers, channel config/status/interrupt registers, FIFO addresses, crop/size registers, buffer length registers, and raw/YUV input-output format constants. `SUN6I_CSI_ADDR_VALUE` converts DMA addresses to register units.

## Control Flow
There is no executable control flow. The macros encode the hardware programming sequence used during bridge stream-on, capture buffer programming, interrupt dispatch, overflow recovery, and PM resume/suspend.

## Dependencies
It depends on kernel bit helpers such as `BIT` and `GENMASK`. Consumers depend on these macros matching the hardware manual and the Allwinner-specific polarity notes in comments.

## Integration Points
Bridge code uses interface and channel-format macros. Capture code uses size, FIFO, and buffer-length macros. Core IRQ handling uses status/enable bits and overflow/frame/VSYNC interrupt bits.

## Risks
Several comments note inverted hardware definitions for polarity and frame/field naming; mistakes here produce subtle image timing or field-order bugs. Incorrect DMA address shifting would corrupt capture buffers.

## Test/Build Signals
Build only validates macro syntax. Runtime signals are correct interrupt acknowledgement, stable capture without FIFO overflows, correct field handling, and valid buffer addresses observed by hardware.
