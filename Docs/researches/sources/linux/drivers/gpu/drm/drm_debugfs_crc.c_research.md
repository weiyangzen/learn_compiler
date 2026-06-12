# Research: sources/linux/drivers/gpu/drm/drm_debugfs_crc.c

## Purpose
`drm_debugfs_crc.c` implements the debugfs ABI for collecting per-frame CRTC CRC samples. It creates `crc/control` and `crc/data` files under each eligible CRTC debugfs directory, lets userspace select a CRC source, and exposes a ring buffer of frame CRC entries.

## Important APIs/Data Structures
- `drm_debugfs_crtc_crc_add()` creates the debugfs CRC directory and files when the CRTC implements `set_crc_source` and `verify_crc_source`.
- `drm_crtc_add_crc_entry()` is the driver-facing enqueue API for sampled CRCs.
- `struct drm_crtc_crc` holds source string, lock, waitqueue, ring-buffer pointers, entry count, values count, open state, and overflow flag.
- `struct drm_crtc_crc_entry` carries frame counter presence, frame number, and CRC values.

## Control Flow
Writing `crc/control` copies a source string from userspace, strips a newline, verifies it, and updates the selected source only while the data file is not open. Opening `crc/data` verifies the source, allocates the fixed-size ring buffer, marks the stream open, and enables the driver source. Reading blocks until data is available unless `O_NONBLOCK` is set, pops one entry, formats frame and CRC values as hex fields, and copies a line to userspace. Release disables the source and frees the buffer.

## Dependencies
The file depends on debugfs, poll/waitqueue APIs, circular buffer macros, CRTC function callbacks, DRM driver atomic-mode checks, and CRTC modeset locking.

## Integration Points
`drm_debugfs_crtc_add()` in `drm_debugfs.c` calls into this file for every CRTC debugfs directory. Drivers integrate by implementing CRC source callbacks and calling `drm_crtc_add_crc_entry()` whenever hardware produces a sample.

## Risks
Only one reader can open `crc/data` at a time. Slow readers overflow the fixed ring buffer and receive dropped samples. Atomic drivers reject opening CRC data when the CRTC is inactive. Source changes are blocked while capture is open, so userspace must close/reopen for source changes.

## Test/Build Signals
Tests should cover source listing, invalid source rejection, busy behavior, blocking and nonblocking reads, poll readiness, release cleanup, inactive atomic CRTC failure, and overflow logging from repeated `drm_crtc_add_crc_entry()` calls.
