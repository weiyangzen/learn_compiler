# Research: sources/linux/drivers/gpu/drm/drm_panel_backlight_quirks.c

## Purpose

This file provides a small DMI/EDID-based quirk table for panels whose firmware or hardware reports unusable backlight behavior. It currently returns overrides such as minimum brightness and brightness masks for known systems and panel identifiers.

## Important APIs/Data Structures

The exported API is `drm_get_panel_backlight_quirk(const struct drm_edid *edid)`. It returns a pointer to a `struct drm_panel_backlight_quirk` on match or an error pointer such as `-ENODATA` or `-EINVAL`.

Local table structures are `struct drm_panel_match`, pairing a DMI field with an expected string, and `struct drm_get_panel_backlight_quirk`, combining up to two DMI matches, an optional `struct drm_edid_ident`, and the resulting quirk. The table `drm_panel_min_backlight_quirks[]` includes Framework, Valve Steam Deck, AYANEO, ZOTAC, and ONE-NETBOOK entries.

## Control Flow

`drm_get_panel_backlight_quirk()` first verifies that DMI support is enabled and that an EDID pointer is present. It then iterates through `drm_panel_min_backlight_quirks[]`, calling `drm_panel_min_backlight_quirk_matches()` for each entry.

The match helper applies all configured filters: primary DMI match, secondary DMI match, and EDID identity match if `ident.panel_id` is set. Entries without an EDID identifier rely on DMI only. The first successful table match returns the embedded quirk pointer; no match returns `ERR_PTR(-ENODATA)`.

## Dependencies

The file depends on Linux DMI helpers, array sizing, module/export support, and DRM EDID helpers. It uses `drm_edid_encode_panel_id()` for static panel identifiers and `drm_edid_match()` for runtime EDID matching.

The table is meaningful only when `CONFIG_DMI` is enabled; otherwise the public API returns `-ENODATA`.

## Integration Points

Backlight and panel code can call `drm_get_panel_backlight_quirk()` after reading a panel EDID to clamp or mask brightness values for known problematic machines. The returned `struct drm_panel_backlight_quirk` is table-owned static data and must not be freed or modified by callers.

The quirk table complements general EDID/backlight probing by encoding platform-specific corrections that cannot be reliably discovered from firmware.

## Risks

The main risk is false positive or false negative matching. DMI-only entries can affect all matching products regardless of EDID, while EDID-specific entries require correct panel ID/name data. Table ordering matters because the first match wins.

Callers must treat error pointers correctly. Passing NULL EDID returns `-EINVAL`, even for DMI-only entries, because the API requires an EDID argument before scanning the table. Adding quirks without sufficiently specific DMI fields could change brightness behavior on unrelated systems.

## Test/Build Signals

Build signals include successful compilation with DRM EDID helpers and both DMI-enabled and DMI-disabled configurations. Runtime signals include expected quirk returns on known DMI/EDID combinations, `-ENODATA` on unsupported systems, `-EINVAL` on NULL EDID, and correct downstream handling of `min_brightness` and `brightness_mask`.
