# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/Kconfig

## Purpose
This Kconfig file defines the staging Allwinner A31-family ISP driver option.

## Important APIs/Data Structures
`config VIDEO_SUN6I_ISP` is a tristate option. It depends on V4L platform/video support, Sunxi architecture or compile-test, PM, common clocks, and DMA. It selects media-controller support, the V4L2 subdev API, DMA-contig and vmalloc vb2 allocators, V4L2 fwnode parsing, and MMIO regmap.

## Control Flow
Kconfig makes the driver selectable when dependencies are met. Built-in or module selection is passed to the subdirectory Makefile through `CONFIG_VIDEO_SUN6I_ISP`.

## Dependencies
The listed dependencies match the implementation's needs for platform resources, runtime PM, clocks, DMA tables, media graphs, subdevices, async fwnode binding, and regmap-backed MMIO.

## Integration Points
The symbol is consumed by `sunxi/Makefile` to enter `sun6i-isp/` and by `sun6i-isp/Makefile` to build the composite object.

## Risks
The help text names multiple ISP families, while the in-file OF match currently covers `allwinner,sun8i-v3s-isp`; broader hardware support requires matching variant data and bindings elsewhere.

## Test/Build Signals
When dependencies are available, `VIDEO_SUN6I_ISP=m` should produce the `sun6i-isp` module. Build should resolve media-controller, vb2, fwnode, and regmap APIs selected here.
