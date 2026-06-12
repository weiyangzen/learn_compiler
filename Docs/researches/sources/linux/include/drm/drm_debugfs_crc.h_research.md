# Research: sources/linux/include/drm/drm_debugfs_crc.h

## Purpose
`drm_debugfs_crc.h` defines the CRTC CRC capture buffer used by DRM debugfs frame-CRC interfaces. It lets drivers publish per-frame CRC values for test and validation workflows.

## Important APIs/Data Structures
`DRM_MAX_CRC_NR` limits each frame entry to ten CRC values. `struct drm_crtc_crc_entry` stores optional frame counter metadata plus the CRC array. `DRM_CRC_ENTRIES_NR` sets the circular queue size to 128 entries. `struct drm_crtc_crc` stores lock, source name, opened/overflow flags, queue entries, head/tail indices, value count, and waitqueue. `drm_crtc_add_crc_entry()` appends frame CRC data when debugfs support exists.

## Control Flow
Userspace configures CRC capture through CRTC callbacks declared in `drm_crtc.h`. Once enabled, the driver calls `drm_crtc_add_crc_entry()` for each sampled frame. Readers block or poll on the waitqueue while entries are produced into the circular buffer.

## Dependencies
The header includes spinlock types, integer types, and wait queues. It forward-declares `struct drm_crtc` and is embedded by `struct drm_crtc`.

## Integration Points
It integrates with CRTC debugfs CRC files, `drm_crtc_funcs.set_crc_source`, `verify_crc_source`, `get_crc_sources`, and display pipeline tests that compare captured frame checksums.

## Risks
Overflow handling matters because the buffer is bounded. Drivers must provide the number of CRC values expected for the selected source and must not write entries after CRC capture is disabled. With `CONFIG_DEBUG_FS` off, `drm_crtc_add_crc_entry()` returns `-EINVAL`, so callers must tolerate disabled instrumentation.

## Test/Build Signals
Build both debugfs-enabled and disabled configurations. Runtime tests should open CRC debugfs files, switch sources including `"auto"`, capture frames, validate value counts, and exercise overflow behavior.
