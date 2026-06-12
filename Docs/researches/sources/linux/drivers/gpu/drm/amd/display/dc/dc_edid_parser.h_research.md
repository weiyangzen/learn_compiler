# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_edid_parser.h

## Purpose
This header declares the small EDID parser bridge used by DC to send CEA extension data to firmware and receive CEA acknowledgments or AMD VSDB information.

## Important APIs/Data Structures
- `dc_edid_parser_send_cea(struct dc *dc, int offset, int total_length, uint8_t *data, int length)`.
- `dc_edid_parser_recv_cea_ack(struct dc *dc, int *offset)`.
- `dc_edid_parser_recv_amd_vsdb(struct dc *dc, int *version, int *min_frame_rate, int *max_frame_rate)`.
- The header forward-declares use through `struct dc` from `dc.h` and raw byte buffers.

## Control Flow
The header has no runtime flow. It defines the call contract that the `.c` implementation fulfills by delegating to initialized DMCU callbacks.

## Dependencies
It includes `dc.h` and uses fixed-width byte types. Consumers must provide valid DC objects and output pointers for acknowledgment or VSDB data.

## Integration Points
The declarations are consumed by EDID handling code that wants firmware-assisted parsing without depending directly on DMCU internals.

## Risks
Because the API uses raw pointers and lengths, callers must preserve buffer lifetime and ensure length/offset consistency. The boolean return value carries all failure modes, so callers need additional context if differentiating unsupported firmware from malformed EDID.

## Test/Build Signals
Compilation verifies the exported prototypes and includes. Runtime validation comes from EDID paths that exercise CEA send/ack and AMD VSDB retrieval on hardware exposing the DMCU callbacks.
