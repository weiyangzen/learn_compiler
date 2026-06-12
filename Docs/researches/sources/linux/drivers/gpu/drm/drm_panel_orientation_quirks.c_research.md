# Research: sources/linux/drivers/gpu/drm/drm_panel_orientation_quirks.c

## Purpose

This file implements a DMI-based table for systems whose built-in panel orientation cannot be probed from firmware. It is intentionally independent of most DRM internals because the same quirk function is also used outside the DRM subsystem, such as by fbdev/efifb code.

## Important APIs/Data Structures

The exported API is `drm_get_panel_orientation_quirk(int width, int height)`, which returns a `DRM_MODE_PANEL_ORIENTATION_*` value or `DRM_MODE_PANEL_ORIENTATION_UNKNOWN`.

When `CONFIG_DMI` is enabled, `struct drm_dmi_panel_orientation_data` stores the expected panel width, height, optional BIOS date whitelist, and orientation. Many static instances represent common portrait LCD dimensions and specific handheld/tablet systems. The large `orientation_data[]` DMI table maps system vendor/product/board matches to those orientation data records.

## Control Flow

With DMI enabled, `drm_get_panel_orientation_quirk()` iterates all matching DMI table entries using `dmi_first_match()`. For each match, it compares the caller-provided width and height against the table's expected resolution. If the entry has no BIOS date list, it immediately returns the table orientation.

For entries with generic DMI strings, the function obtains `DMI_BIOS_DATE` and requires that date to appear in the entry's whitelist through `match_string()`. If no matching entry passes both resolution and optional BIOS-date filters, the function returns `DRM_MODE_PANEL_ORIENTATION_UNKNOWN`.

When `CONFIG_DMI` is disabled, the exported function is a stub that always returns unknown orientation.

## Dependencies

The file depends on Linux DMI matching, module/export support, DRM connector orientation constants, and `drm_utils.h`. It avoids broader DRM dependencies by design, because consumers may be outside the DRM modesetting core.

## Integration Points

Panel, connector, and early framebuffer code can call this function after discovering a native panel resolution. The width/height argument is part of the anti-false-positive filter, especially for devices with generic DMI strings. Consumers use the returned orientation to rotate fbcon or expose panel orientation to userspace when firmware lacks reliable orientation metadata.

## Risks

The table is fragile by nature. Many low-cost or handheld systems share generic DMI strings, so resolution and BIOS-date filters are necessary but can still miss firmware revisions or accidentally match replacement panels. Adding broad DMI matches without dimensions or BIOS-date constraints can rotate the wrong display.

Because this file is shared outside DRM, adding dependencies on DRM-only state or modesetting objects would break the intended build boundary. The function also only encodes static quirks; it cannot account for devices with multiple panels of the same DMI identity unless width/height disambiguates them.

## Test/Build Signals

Build signals include successful compilation as its own module or object with and without `CONFIG_DMI`. Runtime signals include known devices returning the documented left-up/right-up orientation only when native resolution matches, generic-string devices requiring BIOS-date matches, and all unsupported or non-DMI platforms returning `DRM_MODE_PANEL_ORIENTATION_UNKNOWN`.
