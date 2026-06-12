# Research: sources/linux/drivers/media/platform/nvidia/Makefile

## Purpose
This Makefile includes the Tegra VDE subdirectory in the NVIDIA media platform build.

## Important APIs/data structures
The single rule is `obj-y += tegra-vde/`, which always descends into the Tegra VDE directory. The actual driver object is still gated by the subdirectory Makefile and Kconfig symbol.

## Control flow
Kbuild visits `tegra-vde/` while building this media platform directory, then applies the subdirectory rules for `CONFIG_VIDEO_TEGRA_VDE`.

## Dependencies
The rule depends on the `tegra-vde` subdirectory and its Makefile.

## Integration points
This is the build-system bridge from NVIDIA media platform aggregation to the Tegra VDE decoder driver.

## Risks
Always descending into the subdirectory is normal for Kbuild, but any syntax error in the subdirectory Makefile can affect the parent directory even when the driver is disabled.

## Test/build signals
Successful traversal of the NVIDIA media platform build and correct conditional build of `tegra-vde.o` under `CONFIG_VIDEO_TEGRA_VDE` are the expected signals.
