# Research: sources/linux/drivers/staging/media/Kconfig

## Purpose
This file defines the top-level staging media driver configuration menu. It gates staging media drivers behind `STAGING_MEDIA` and `MEDIA_SUPPORT`, and includes both active and deprecated staging media subtrees.

## Important APIs/Data Structures
`menuconfig STAGING_MEDIA` is a boolean top-level switch defaulting to `n`. When enabled with `MEDIA_SUPPORT`, it sources Kconfig files for atomisp, av7110, imx, ipu3, ipu7, max96712, meson/vdec, sunxi, and tegra-video. It also defines `menuconfig STAGING_MEDIA_DEPRECATED`.

## Control Flow
Kconfig first exposes the staging media menu, then conditionally sources active drivers under `if STAGING_MEDIA && MEDIA_SUPPORT`. Deprecated drivers are sourced only under `STAGING_MEDIA_DEPRECATED`.

## Dependencies
The top-level active subtree depends on `MEDIA_SUPPORT`. Individual sourced files add their own architecture, bus, and subsystem dependencies.

## Integration Points
This file integrates staging media drivers into the broader Linux media Kconfig hierarchy and provides the entry point for atomisp configuration.

## Risks
Because `STAGING_MEDIA` defaults to off, all child drivers are hidden unless explicitly enabled. The help text warns that APIs may not match stable V4L/DVB/RC expectations and may change.

## Test/Build Signals
Signals include `STAGING_MEDIA` appearing in media configuration and child menus becoming visible only when both staging media and media support are enabled.
