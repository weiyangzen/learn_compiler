# Research: sources/linux/include/drm/gud.h

## Purpose
Defines the USB Generic Display (GUD) wire protocol shared by host and USB display gadget/device implementations. It captures descriptors, modes, connector state, properties, pixel formats, bulk-buffer setup, and control request IDs.

## Important APIs/Data Structures
`struct gud_display_descriptor_req`, `gud_display_mode_req`, `gud_connector_descriptor_req`, `gud_set_buffer_req`, and `gud_state_req` are packed protocol records with little-endian integer fields. Important constants include `GUD_DISPLAY_MAGIC`, `GUD_DISPLAY_FLAG_*`, `GUD_COMPRESSION_LZ4`, connector type/status IDs, pixel formats, rotation flags, property IDs, and `GUD_REQ_*` request numbers.

## Control Flow
The intended flow is descriptor discovery, format/property/connector enumeration, optional connector force-detect and status polling, mode or EDID retrieval, state check/commit, controller/display enable, and repeated `GUD_REQ_SET_BUFFER` plus bulk transfers for framebuffer updates.

## Dependencies
Depends only on Linux integer types and bit helpers via `<linux/types.h>`. All protocol layout is self-contained in this header and uses `__packed` for USB payload ABI stability.

## Integration Points
Integrates DRM display concepts with a USB control/bulk transport: DRM modes map to `gud_display_mode_req`, connector properties map to GUD property IDs, and framebuffer damage/flush paths use `gud_set_buffer_req` before bulk data.

## Risks
The structures are wire ABI; changing field order, size, endianness, request numbers, or property IDs breaks host/device compatibility. `FULL_UPDATE` cannot be combined with compression, and variable-length arrays require careful bounds checks against the advertised maximum counts.

## Test/Build Signals
Build signals are compile compatibility for packed structures and constants. Runtime signals are successful descriptor magic/version checks, accepted state-check/commit requests, correct status handling after SET requests, and framebuffer updates that match advertised format/compression limits.
