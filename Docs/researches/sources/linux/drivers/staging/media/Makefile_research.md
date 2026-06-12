# Research: sources/linux/drivers/staging/media/Makefile

## Purpose
This Makefile maps staging media Kconfig symbols to subdirectory builds.

## Important APIs/Data Structures
It uses `obj-$(CONFIG_...) +=` entries for deprecated atmel ISC, atomisp, imx, max96712, meson/vdec, sunxi, tegra-video, ipu3, ipu7, and av7110.

## Control Flow
kbuild descends into each media staging subdirectory only when the matching configuration symbol is enabled.

## Dependencies
It depends on symbols defined in the sourced media Kconfig files and on the listed subdirectories.

## Integration Points
The file connects staging media subsystem selections to the actual build graph, including `CONFIG_INTEL_ATOMISP` to `atomisp/`.

## Risks
Symbol/subdirectory mismatches would silently omit or break a driver family. Deprecated and active drivers share this top-level file, so configuration gating must remain clear.

## Test/Build Signals
Signals include kbuild entering `atomisp/` when `CONFIG_INTEL_ATOMISP` is enabled and not otherwise.
