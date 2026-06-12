# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/Makefile

## Purpose
This Makefile defines the Sun6i ISP composite module and its implementation objects.

## Important APIs/Data Structures
`sun6i-isp-y` lists `sun6i_isp.o`, `sun6i_isp_proc.o`, `sun6i_isp_capture.o`, and `sun6i_isp_params.o`. `obj-$(CONFIG_VIDEO_SUN6I_ISP) += sun6i-isp.o` binds that composite to the Kconfig symbol.

## Control Flow
Kbuild links the listed objects into a built-in driver or module based on `CONFIG_VIDEO_SUN6I_ISP`.

## Dependencies
It depends on the Kconfig-selected V4L2, media-controller, vb2, fwnode, PM, clock, DMA, and regmap support needed by the listed source files.

## Integration Points
This is the build integration point for the ISP core, processor subdev, capture video node, and params meta-output node.

## Risks
Leaving one component out would break the media graph or link-time symbols because the core setup sequence calls all three subcomponents.

## Test/Build Signals
A successful build should link `sun6i-isp.o` and, for module builds, emit `sun6i-isp.ko` with all setup/cleanup symbols resolved.
