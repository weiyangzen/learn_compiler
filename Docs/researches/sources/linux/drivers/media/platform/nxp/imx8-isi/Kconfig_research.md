# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/Kconfig

## Purpose

This Kconfig file declares configuration symbols for the i.MX8 Image Sensor Interface driver and its optional memory-to-memory support.

## Important APIs/Data Structures

- `config VIDEO_IMX8_ISI` is a tristate option for the ISI V4L2 driver.
- `config VIDEO_IMX8_ISI_M2M` is a boolean option that enables the driver's M2M processing path.
- `VIDEO_IMX8_ISI` selects required media/V4L2/vb2 helper infrastructure: `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, and `VIDEOBUF2_DMA_CONTIG`.
- `V4L2_MEM2MEM_DEV` is selected only when `VIDEO_IMX8_ISI_M2M` is enabled.

## Control Flow

The file has declarative build-time flow. Enabling `VIDEO_IMX8_ISI` permits the object defined in the Makefile to be built as built-in or module. Enabling `VIDEO_IMX8_ISI_M2M` additionally compiles M2M-specific source and exposes non-stub M2M registration helpers through `imx8-isi-core.h`.

## Dependencies

- `VIDEO_IMX8_ISI` depends on `ARCH_MXC || COMPILE_TEST`, `HAS_DMA && PM`, and `VIDEO_DEV`.
- `VIDEO_IMX8_ISI_M2M` depends on `VIDEO_IMX8_ISI`.
- The selected symbols connect the driver to the media-controller graph, fwnode parsing, V4L2 subdev API, DMA-contiguous vb2 allocator, and optional M2M framework.

## Integration Points

- The parent NXP media platform Kconfig is expected to source this file.
- The Makefile consumes `CONFIG_VIDEO_IMX8_ISI`, `CONFIG_VIDEO_IMX8_ISI_M2M`, and `CONFIG_DEBUG_FS`.
- The core header uses `CONFIG_VIDEO_IMX8_ISI_M2M` to choose real prototypes or inline no-op stubs for M2M helpers.

## Risks

- `VIDEO_IMX8_ISI_M2M` is boolean, not tristate, so its compiled presence follows the parent object rather than becoming independently loadable.
- The core driver depends on PM; build or runtime assumptions about runtime PM and clock gating are therefore central to the implementation.
- Missing source of this Kconfig from the parent menu would make the driver unreachable despite source availability.

## Test/Build Signals

- `CONFIG_VIDEO_IMX8_ISI=m` should build `imx8-isi.ko` with capture/crossbar/gasket/hw/pipe/video objects.
- Enabling `CONFIG_VIDEO_IMX8_ISI_M2M=y` should add M2M object code and require `V4L2_MEM2MEM_DEV`.
- Enabling `CONFIG_DEBUG_FS=y` should allow the debug object to be added by the Makefile.
