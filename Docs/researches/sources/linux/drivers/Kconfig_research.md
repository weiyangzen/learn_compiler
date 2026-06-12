# Research: sources/linux/drivers/Kconfig

## Purpose
This is the top-level Kconfig menu for the Linux `drivers/` subtree. It defines the “Device Drivers” menu and sources the configuration files for nearly every driver subsystem, including compute acceleration through `drivers/accel/Kconfig`.

## Important APIs/data structures
- `menu "Device Drivers"` / `endmenu`: establishes the top-level menu.
- `config PC104`: one local boolean option in this file.
- `source "drivers/.../Kconfig"` lines: the dominant mechanism, delegating actual option definitions to subsystem-specific Kconfig files.

## Control flow
Kconfig processing enters the “Device Drivers” menu, then sequentially includes subsystem Kconfig files in a curated order. The comments document ordering constraints, e.g. keeping I/O buses first and placing `drivers/input` before `drivers/char`. This file eventually sources `drivers/accel/Kconfig`, which is the entry point for the acceleration framework covered by the AMD XDNA subset.

## Dependencies
- Kconfig language infrastructure rather than C code.
- Dozens of subordinate Kconfig files across the driver tree.

## Integration points
- Acts as the root configuration aggregator for `drivers/`.
- Pulls in `drivers/accel/Kconfig`, which in turn exposes AMD XDNA options.
- Ordering here influences menu structure and dependency visibility for every driver subsystem.

## Risks
- Misordering `source` lines can create confusing menus or broken dependency discovery even when individual subsystem Kconfig files are correct.
- Changes here have very broad blast radius because the file is shared by the entire driver tree.
- Because this file is mostly delegation, omissions are easier to make than syntax errors; a subsystem can disappear from configuration if its `source` line is removed.

## Test/build signals
- There is no executable logic, so validation comes from `make menuconfig`/`nconfig` usability and successful dependency resolution.
- The presence of `source "drivers/accel/Kconfig"` is the key build signal for this subset: without it, the accel framework would be unreachable from configuration.
