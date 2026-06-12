# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_hwdb.c

## Purpose
Provides a small hardware database for supported Verisilicon DC identities and their display count and plane format capabilities.

## Important APIs/Data Structures
Two format arrays currently list RGB formats with and without nominal YUV444 support, though both arrays still contain only RGB formats with TODO comments for non-RGB. `vs_chip_identities[]` matches model, revision, and customer id. `vs_fill_chip_identity()` reads registers and copies the matching identity.

## Control Flow
`vs_fill_chip_identity()` reads model, revision, and customer id through regmap, searches the static table, accepts exact customer id or wildcard `~0U`, copies the identity into caller storage, fixes customer id to the actual register value, and returns `-EINVAL` on no match.

## Dependencies
Uses DRM fourcc constants, Linux errno, `vs_dc_top_regs.h`, and `vs_hwdb.h`.

## Integration Points
Called by `vs_dc_probe()` before DRM initialization. The resulting `dc->identity` controls display count and the primary plane format list used by `vs_primary_plane_init()`.

## Risks
Wildcard entries can shadow more specific entries if ordered incorrectly. Format arrays must match what `drm_format_to_vs_format()` and hardware can actually program.

## Test/Build Signals
Runtime signals include successful chip identity log and no `-EINVAL` probe failure. Build catches missing fourcc constants or identity type changes.
