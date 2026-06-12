# Research: sources/linux/drivers/staging/media/tegra-video/Makefile

## Purpose
Describes how the Tegra staging video driver is linked from common host1x/V4L2 files and SoC-specific backends.

## Important APIs/Data Structures
`tegra-video-objs` always includes `video.o`, `vi.o`, `vip.o`, and `csi.o`. Conditional object additions include `tegra20.o` for Tegra2x/Tegra3x and `tegra210.o` for Tegra210. `obj-$(CONFIG_VIDEO_TEGRA)` emits the `tegra-video.o` module or built-in object.

## Control Flow
Kbuild evaluates the selected architecture symbols, appends the matching SoC object files, then links all selected objects into the single `tegra-video` driver.

## Dependencies
Depends on Kconfig symbols `CONFIG_VIDEO_TEGRA`, `CONFIG_ARCH_TEGRA_2x_SOC`, `CONFIG_ARCH_TEGRA_3x_SOC`, and `CONFIG_ARCH_TEGRA_210_SOC`.

## Integration Points
Connects common files that declare exported platform drivers with SoC data definitions needed by OF match tables. Without the right SoC object, references such as `tegra20_vi_soc` or `tegra210_csi_soc` would not resolve.

## Risks
The same `tegra20.o` backs both Tegra2x and Tegra3x, so conditional definitions inside that file must cover both. Building a platform driver without its SoC object would create link failures.

## Test/Build Signals
Build output should contain one `tegra-video` module/object. Link failures around `tegra*_vi_soc`, `tegra*_csi_soc`, or `tegra20_vip_soc` identify Makefile/Kconfig mismatches.
