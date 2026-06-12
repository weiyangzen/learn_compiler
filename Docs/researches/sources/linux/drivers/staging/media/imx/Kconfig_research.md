# Research: sources/linux/drivers/staging/media/imx/Kconfig

## Purpose
This Kconfig fragment defines the staging i.MX5/6 V4L2 media driver option.

## Important APIs/data structures
- `VIDEO_IMX_MEDIA` is a tristate option labeled `i.MX5/6 V4L2 media drivers`.
- Dependencies require `ARCH_MXC || COMPILE_TEST`, DMA support, `VIDEO_DEV`, and `IMX_IPUV3_CORE`.
- Selected subsystems include media controller, V4L2 fwnode, V4L2 mem2mem, vb2 DMA-contig, and V4L2 subdev API.

## Control flow
When selected, this option enables the i.MX staging media objects listed in the local Makefile. Dependency resolution ensures IPUv3 and video/media infrastructure are present.

## Dependencies
The option depends on i.MX architecture support or compile-test mode, DMA, video device core, and IPUv3 core. It selects media/controller helpers required by the files in this directory.

## Integration points
The symbol controls build inclusion of common i.MX media helpers, i.MX6 media device code, CSI, MIPI CSI-2, and IC preprocess subdevices.

## Risks
Since it selects multiple objects under one symbol, partial feature disabling is not available at this level. Compile-test coverage may not exercise all runtime IPU/CSI paths.

## Test/build signals
Build with `CONFIG_VIDEO_IMX_MEDIA=m/y` should compile the local Makefile objects. Configuration checks should confirm all selected media and vb2 dependencies are available.
