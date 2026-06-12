# Research: sources/linux/drivers/gpu/drm/drm_displayid.c

## Purpose
`drm_displayid.c` implements iteration over DisplayID blocks embedded in EDID extension blocks. It validates DisplayID section boundaries and checksums, applies known quirks, records base-section metadata, and exposes an iterator used by DRM EDID parsing code.

## Important APIs/Data Structures
- `struct displayid_quirk` maps a `drm_edid_ident` to quirk bits.
- `displayid_iter_edid_begin()` initializes `struct displayid_iter` with the EDID and matching quirks.
- `__displayid_iter_next()` advances to the next `struct displayid_block`.
- `displayid_iter_end()` clears iterator state.
- `displayid_version()` and `displayid_primary_use()` return metadata captured from the first DisplayID section.

## Control Flow
Iteration starts with zeroed state and an EDID pointer. `__displayid_iter_next()` first tries to advance within the current DisplayID section; when exhausted, it calls `find_next_displayid_extension()` to locate the next `DISPLAYID_EXT` EDID extension. The extension path skips the EDID extension tag byte, validates the DisplayID header and checksum, bounds the section length to the described data bytes, and then returns blocks until no more valid sections exist.

## Dependencies
The file depends on `drm_edid_match()` and `drm_edid_find_extension()` from the EDID core, `DRM_NOTE` logging, and definitions from `drm_displayid_internal.h`. It also includes `drm_crtc_internal.h` for internal EDID helper declarations.

## Integration Points
DisplayID block consumers use `displayid_iter_for_each()` from the internal header, then inspect block tags and payload structs. The iterator caches DisplayID structure revision and primary use/product type for consumers that need version-specific parsing rules.

## Risks
Checksum failures normally reject a section, except for a hard-coded panel quirk that ignores invalid checksums. Invalid block lengths terminate iteration for that section. The iterator trusts packed byte layouts, so malformed EDID data must be constrained by the length checks before casting.

## Test/Build Signals
Tests should include valid multi-extension EDIDs, truncated headers, blocks with oversized `num_bytes`, checksum failures, the checksum-ignore quirk identity, and correct capture of base-section version/primary-use fields.
