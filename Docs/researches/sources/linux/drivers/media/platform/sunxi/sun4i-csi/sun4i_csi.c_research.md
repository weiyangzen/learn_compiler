# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.c

## Purpose
This file is the sun4i CSI platform-driver core. It acquires hardware resources, initializes media/V4L2 entities, registers the async notifier for the sensor, and manages runtime PM.

## Important APIs/Data Structures
Key structures are `sun4i_csi_traits` for SoC capabilities and `struct sun4i_csi` from the header for device state. Important APIs include `media_device_init/register`, `v4l2_async_nf_*`, `media_create_pad_link`, `devm_platform_ioremap_resource`, clock/reset APIs, and runtime PM callbacks.

## Control Flow
Probe allocates `struct sun4i_csi`, loads OF match traits, initializes the media and V4L2 roots, maps registers, gets IRQ/clocks/reset, initializes the local bridge subdev and video pad, registers DMA/vb2 support, and registers an async notifier for the remote sensor endpoint. When the remote subdev binds, the driver records its source pad; when notifier completion fires, it registers the local subdev, video device, media device, pad links, and subdev nodes.

## Dependencies
It depends on `sun4i_csi.h` for register definitions and cross-file prototypes, `sun4i_dma.c` for DMA registration, and `sun4i_v4l2.c` for video/subdev ops. Hardware dependencies include MMIO, IRQ, bus/ram clocks, optional ISP clock, reset control, and a firmware graph endpoint.

## Integration Points
The media graph links remote sensor source to the CSI bridge sink, then CSI bridge source to the capture video node. Runtime PM enables the hardware before V4L2 use, and the DMA path uses the IRQ obtained here.

## Risks
`clk_set_rate(csi->isp_clk, ...)` and `clk_prepare_enable(csi->isp_clk)` are called in runtime resume even for variants where `has_isp` is false, so null or optional-clock behavior is a critical assumption. Link validation for the video entity only warns and returns success, leaving format mismatches to other paths or userspace. Error paths unregister media before every entity may have been registered, so ordering depends on media helpers tolerating partial setup.

## Test/Build Signals
Build signals are OF match table/module alias generation and successful link with the DMA/V4L2 units. Runtime signals are probe logs, media graph creation, remote sensor async binding, and runtime PM clock/reset transitions when the video node is opened.
