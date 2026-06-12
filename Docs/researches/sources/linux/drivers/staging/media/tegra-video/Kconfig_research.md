# Research: sources/linux/drivers/staging/media/tegra-video/Kconfig

## Purpose
Defines the Kconfig switches for the staging NVIDIA Tegra VI/CSI/VIP video driver and its optional Tegra210 test-pattern-generator mode.

## Important APIs/Data Structures
`CONFIG_VIDEO_TEGRA` is a tristate that builds the `tegra-video` module and selects media-controller, videobuf2 DMA-contig, and V4L2 fwnode support. `CONFIG_VIDEO_TEGRA_TPG` is a bool that enables internal TPG mode for Tegra210 builds.

## Control Flow
Kernel configuration first enables the base driver when Host1x and V4L2 video support are present. If the base driver and `ARCH_TEGRA_210_SOC` are enabled, TPG mode can be selected, changing runtime graph setup in the driver to internal CSI-generated sources.

## Dependencies
Depends on `TEGRA_HOST1X` and `VIDEO_DEV` for the base driver, and on `VIDEO_TEGRA` plus `ARCH_TEGRA_210_SOC` for TPG. It selects `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_FWNODE`.

## Integration Points
Feeds the local Makefile and conditional compilation in `csi.c`, `vi.c`, `video.c`, and SoC files. The TPG option changes channel allocation, format enumeration, control setup, and media-link registration paths.

## Risks
Missing Host1x or V4L2 dependencies prevents selection. Enabling TPG creates an internal test graph instead of the normal async sensor graph, so it is not equivalent to production sensor capture.

## Test/Build Signals
Build signals are the visibility of `VIDEO_TEGRA` and the module name `tegra-video`. Runtime signals include V4L2/media device registration for the base driver and TPG video nodes when `VIDEO_TEGRA_TPG` is enabled.
