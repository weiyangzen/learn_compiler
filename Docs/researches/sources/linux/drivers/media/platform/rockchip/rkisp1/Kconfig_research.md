# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/Kconfig

## Purpose
This Kconfig entry defines the build-time configuration symbol for the Rockchip ISP1 V4L2/media driver.

## Important APIs/data structures
The key symbol is `VIDEO_ROCKCHIP_ISP1`, a tristate option named "Rockchip Image Signal Processing v1 Unit driver". It depends on V4L platform driver support, V4L2 video device support, OF, and either Rockchip, MXC, or compile-test architecture coverage. It selects media-controller, V4L2 subdev API, vb2 DMA-contig, vb2 vmalloc, fwnode, generic MIPI D-PHY, and V4L2 ISP support.

## Control flow
Kconfig has no runtime flow. Its selection controls whether the `rockchip-isp1` object from the Makefile is built in, built as a module, or omitted.

## Dependencies
The dependency and select lines define the compile environment expected by the RKISP1 source files: media graph entities, V4L2 subdevs, videobuf2 memory backends, firmware endpoint parsing, PHY support, and ISP control infrastructure.

## Integration points
The Makefile consumes `CONFIG_VIDEO_ROCKCHIP_ISP1` through `obj-$(CONFIG_VIDEO_ROCKCHIP_ISP1) += rockchip-isp1.o`. The help text states the module name is `rockchip-isp1`.

## Risks
Selecting broad media/vb2/PHY dependencies is necessary for the driver, but build coverage still depends on external files listed by the Makefile. The help text names RK3399 specifically while the listed driver code supports PX30 and i.MX8MP variants too, so user-facing configuration text may be narrower than the code.

## Test/build signals
Build signals are `=m` module build producing `rockchip-isp1` and `=y` built-in compilation. `COMPILE_TEST` should allow non-target architecture build coverage when dependencies are satisfied.
