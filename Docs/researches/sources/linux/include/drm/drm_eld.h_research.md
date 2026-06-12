# Research: sources/linux/include/drm/drm_eld.h

## Purpose
`drm_eld.h` defines HDMI/DP ELD byte offsets, bit masks, and helpers for extracting or writing audio capability data. ELD describes monitor audio properties derived from EDID/CTA data.

## Important APIs/Data Structures
The file defines header and baseline block offsets, ELD version fields, monitor-name length, SAD count, connection type, audio sync delay, speaker allocation, port ID, manufacturer/product fields, and the `DRM_ELD_CEA_SAD()` offset macro. Helpers include `drm_eld_mnl()`, `drm_eld_sad_get()`, `drm_eld_sad_set()`, `drm_eld_sad()`, `drm_eld_sad_count()`, `drm_eld_calc_baseline_block_size()`, `drm_eld_size()`, `drm_eld_get_spk_alloc()`, and `drm_eld_get_conn_type()`.

## Control Flow
Audio-capable connector code constructs or receives an ELD byte buffer, sets baseline length and monitor/audio fields, and uses SAD helpers to read or write short audio descriptors. Consumer code validates ELD version and monitor-name length before locating SAD data.

## Dependencies
It includes `linux/types.h` and forward-declares `struct cea_sad`, which is defined in the EDID header.

## Integration Points
It integrates with HDMI/DP connector audio setup, EDID audio descriptor parsing, ALSA HDMI codec handoff, and sink capability reporting.

## Risks
ELD is byte-indexed and easy to mis-size; monitor-name length above 16 invalidates SAD location in the helper. Version values other than CEA861D/canned are rejected by `drm_eld_sad()`. Callers must ensure buffers are large enough for offsets implied by MNL and SAD count.

## Test/Build Signals
Tests should exercise ELD size calculation, SAD offset/count extraction, speaker and connection type masks, invalid version/MNL handling, and round-tripping SAD get/set.
