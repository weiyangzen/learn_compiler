# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN6I_CSI`, the Allwinner A31-generation CSI controller driver used by several Sunxi SoCs.

## Important APIs/Data Structures
The symbol selects media controller, V4L2 subdev API, DMA-contig videobuf2, V4L2 fwnode parsing, and `REGMAP_MMIO`. These match the driver's media graph, async endpoints, capture queue, and regmap-based MMIO access.

## Control Flow
When dependencies are satisfied, the tristate controls whether the composite `sun6i-csi` object is built in, as a module, or not built.

## Dependencies
The option depends on V4L2 platform/video support, `ARCH_SUNXI` or `COMPILE_TEST`, runtime PM, common clock, reset controller, and DMA support.

## Integration Points
It gates the Makefile that links `sun6i_csi.c`, `sun6i_csi_bridge.c`, and `sun6i_csi_capture.c`. The help text documents A31, A83T, H3, V3/V3s, and A64 style hardware support.

## Risks
The driver can compile under `COMPILE_TEST`, but runtime support still depends on correct firmware graph endpoints, clocks, resets, IRQs, and optional ISP topology.

## Test/Build Signals
Useful build signals are successful compile/link with `REGMAP_MMIO`, media controller, and vb2 DMA-contig enabled. Runtime visibility of the option in config menus confirms dependency satisfaction.
