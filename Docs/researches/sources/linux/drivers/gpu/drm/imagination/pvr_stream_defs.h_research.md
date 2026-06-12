# Research: sources/linux/drivers/gpu/drm/imagination/pvr_stream_defs.h

## Purpose
This header exposes the predefined PowerVR command-stream descriptors implemented in `pvr_stream_defs.c`.

## Important APIs/Data Structures
- Extern descriptors for geometry, fragment, compute, transfer, static render context, and static compute context streams.
- Includes `pvr_stream.h` for `struct pvr_stream_cmd_defs`.

## Control Flow
There is no control flow. Other modules include this header to select the descriptor passed into `pvr_stream_process()`.

## Dependencies
- `pvr_stream.h` for stream descriptor types.
- The definitions must be linked from `pvr_stream_defs.c`.

## Integration Points
- Job creation paths can include this header instead of knowing internal descriptor arrays.
- It provides the public boundary between stream decode logic and per-command descriptor data.

## Risks
- Any descriptor declared here must remain defined exactly once in `pvr_stream_defs.c`.
- Adding a new command type requires updating both this header and the descriptor implementation.

## Test/Build Signals
- Linker errors catch missing definitions.
- Compile errors catch type drift in `pvr_stream.h`.
