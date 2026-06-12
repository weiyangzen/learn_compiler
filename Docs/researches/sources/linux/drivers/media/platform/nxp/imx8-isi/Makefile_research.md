# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/Makefile

## Purpose

This Makefile defines how the i.MX8 ISI driver is assembled into the `imx8-isi` composite object and how optional debugfs and M2M pieces are included.

## Important APIs/Data Structures

- `imx8-isi-y` lists mandatory objects: `imx8-isi-core.o`, `imx8-isi-crossbar.o`, `imx8-isi-gasket.o`, `imx8-isi-hw.o`, `imx8-isi-pipe.o`, and `imx8-isi-video.o`.
- `imx8-isi-$(CONFIG_DEBUG_FS)` conditionally adds `imx8-isi-debug.o`.
- `imx8-isi-$(CONFIG_VIDEO_IMX8_ISI_M2M)` conditionally adds `imx8-isi-m2m.o`.
- `obj-$(CONFIG_VIDEO_IMX8_ISI) += imx8-isi.o` attaches the composite object to the kernel build.

## Control Flow

The Makefile is build-system control flow only. Kbuild merges all selected `imx8-isi-*` object files into `imx8-isi.o`, then builds that object built-in or modular depending on `CONFIG_VIDEO_IMX8_ISI`.

## Dependencies

- Consumes `CONFIG_VIDEO_IMX8_ISI`, `CONFIG_DEBUG_FS`, and `CONFIG_VIDEO_IMX8_ISI_M2M`.
- Depends on the source files named in the object lists, including files outside this work item (`imx8-isi-pipe.c`, `imx8-isi-video.c`, and optionally `imx8-isi-m2m.c`).

## Integration Points

- Works with the sibling `Kconfig` file to include optional features.
- Determines link composition for symbols declared in `imx8-isi-core.h`, such as crossbar, hardware, gasket, debug, pipe, video, and optional M2M helpers.

## Risks

- The selected object list means `imx8-isi-core.c` references must be satisfied by files not included in this research item; partial builds of only listed files would fail.
- Debugfs code is compiled only when `CONFIG_DEBUG_FS` is enabled, while the header provides no-op stubs otherwise.
- Optional M2M helpers rely on the Kconfig/Makefile/header conditions staying aligned.

## Test/Build Signals

- With `CONFIG_VIDEO_IMX8_ISI=y/m`, the mandatory six object files should compile and link into one driver.
- With `CONFIG_DEBUG_FS=y`, `imx8-isi-debug.o` should be included.
- With `CONFIG_VIDEO_IMX8_ISI_M2M=y`, `imx8-isi-m2m.o` should be included and M2M symbols should resolve.
