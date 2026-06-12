# Research: sources/linux/drivers/media/platform/arm/Kconfig

## Purpose
This Kconfig fragment creates the ARM media platform driver menu and includes the Mali-C55 ISP driver configuration.

## Important APIs/Data Structures
- `comment "ARM media platform drivers"` labels the menu section.
- `source "drivers/media/platform/arm/mali-c55/Kconfig"` delegates actual driver options to the Mali-C55 subdirectory.

## Control Flow
During Kconfig parsing, the media platform hierarchy reaches this file and displays the ARM media platform section. The `source` statement then parses the Mali-C55 Kconfig so `CONFIG_VIDEO_MALI_C55` becomes visible when its dependencies are satisfied.

## Dependencies
The file depends only on the Kconfig inclusion path used by the Linux media platform tree. Its only child dependency is the existence of `drivers/media/platform/arm/mali-c55/Kconfig`.

## Integration Points
- Integrated from the parent media platform Kconfig outside this listed subset.
- Feeds the ARM subdirectory build by allowing `CONFIG_VIDEO_MALI_C55` to be selected.

## Risks
- If the directory layout changes, the hard-coded `source` path must be updated.
- This file exposes no guard around the child include, so a missing Mali-C55 Kconfig breaks configuration parsing.

## Test/Build Signals
No build was run for this report. `make menuconfig` or `make olddefconfig` should show the ARM media platform comment and parse the Mali-C55 option without Kconfig errors.
