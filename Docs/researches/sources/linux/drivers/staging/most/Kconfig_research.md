# Research: sources/linux/drivers/staging/most/Kconfig

## Purpose
This Kconfig file defines the staging MOST component menu and includes the selectable MOST component drivers in this subtree.

## Important APIs and Data Structures
`menuconfig MOST_COMPONENTS` is a tristate "MOST support" option. It depends on `HAS_DMA`, `CONFIGFS_FS`, and `MOST`, defaults to disabled, and documents the core module name as `most_core`. When enabled, it sources the net, video, and DIM2 component Kconfig files.

## Control Flow
Kconfig evaluation first decides whether the MOST component menu is enabled. Only inside `if MOST_COMPONENTS` are `MOST_NET`, `MOST_VIDEO`, and `MOST_DIM2` options made visible.

## Dependencies
The configuration depends on DMA support, configfs, and the broader MOST core symbol. Individual component dependencies are defined in their own Kconfig files.

## Integration Points
This file gates `drivers/staging/most/Makefile`, which descends into enabled component directories. It groups network, video, and MediaLB DIM2 access components under one staging menu.

## Risks
If `MOST_COMPONENTS` is off, component drivers are not selectable even if their own dependencies are met. The prompt and help mention core support, but component operation still requires at least one hardware interface and often a userspace-facing component.

## Test and Build Signals
Build signals include `CONFIG_MOST_COMPONENTS` exposing and enabling component symbols. Runtime validation requires the selected component modules to register with MOST core and match a hardware interface driver.
