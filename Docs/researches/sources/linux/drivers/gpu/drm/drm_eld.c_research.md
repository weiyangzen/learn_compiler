# Research: sources/linux/drivers/gpu/drm/drm_eld.c

## Purpose
`drm_eld.c` provides small exported helpers for converting Short Audio Descriptors between the byte layout stored in an ELD buffer and DRM's `struct cea_sad` representation.

## Important APIs/Data Structures
- `drm_eld_sad_get()` reads one SAD from an ELD buffer into `struct cea_sad`.
- `drm_eld_sad_set()` writes one `struct cea_sad` into an ELD buffer.
- `drm_eld_sad_count()`, `drm_eld_mnl()`, and `DRM_ELD_CEA_SAD()` are used to bound-check the requested SAD index and compute the byte offset after the monitor-name field.
- The actual byte packing and unpacking is delegated to `drm_edid_cta_sad_set()` and `drm_edid_cta_sad_get()`.

## Control Flow
Both exported functions first compare `sad_index` against the count encoded in the ELD. If the index is out of range, they return `-EINVAL`. On success, they calculate the SAD pointer using the ELD monitor-name length and index. `drm_eld_sad_get()` decodes three ELD bytes into a `cea_sad`; `drm_eld_sad_set()` encodes a `cea_sad` back into three bytes.

## Dependencies
The file depends on DRM EDID helpers for CTA SAD packing, DRM ELD layout helpers/macros, and Linux symbol export support.

## Integration Points
The connector ELD buffer is populated in `drm_edid.c` from EDID CTA audio blocks. These helpers provide a public, type-safe way for DRM audio integration code or drivers to inspect or modify individual SAD entries without duplicating the ELD offset and CTA byte-packing logic.

## Risks
The helpers trust that the caller supplied a valid ELD buffer large enough for its encoded SAD count and monitor-name length; they only validate the index against the count. Incorrect ELD contents can therefore still produce out-of-bounds accesses at a higher layer if the buffer itself is malformed or truncated.

## Test/Build Signals
Build signals are successful DRM ELD/EDID compilation and symbol export. Functional tests should cover zero SADs, last valid SAD index, out-of-range `-EINVAL`, and round-tripping a `struct cea_sad` through `drm_eld_sad_set()` followed by `drm_eld_sad_get()`.
