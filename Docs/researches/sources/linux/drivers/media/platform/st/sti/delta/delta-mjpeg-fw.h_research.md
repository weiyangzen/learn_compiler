# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mjpeg-fw.h

## Purpose
This header defines the MJPEG firmware command/status ABI used by the DELTA MJPEG decoder backend.

## Important APIs/data structures
Important structures are `jpeg_decoded_buffer_address_t`, `jpeg_display_buffer_address_t`, `jpeg_video_decode_init_params_t`, `jpeg_decode_params_t`, and `jpeg_decode_return_params_t`. Enums describe reconstruction/display enable modes, horizontal and vertical decimation factors, decoding errors, decoding mode, and additional flags such as CEH and raster/420MB output.

## Control flow
There is no executable flow. `delta-mjpeg-dec.c` fills initialization and decode parameter structures, passes their physical addresses through IPC, and reads `jpeg_decode_return_params_t` after firmware completion.

## Dependencies
The header uses fixed-width kernel integer types and must remain layout-compatible with firmware. It is consumed by the MJPEG decoder backend.

## Integration points
This file is the protocol contract between host driver and JPEG firmware. It maps DELTA frame buffers to firmware display/reconstruction addresses and maps firmware error codes back into stream or decode counters.

## Risks
Changing enum values, field order, or field sizes would break firmware communication. Error classification in the decoder depends on these exact values. Physical addresses are represented in 32-bit fields, so platform address assumptions matter.

## Test/build signals
Compilation only confirms the host side can build. Runtime validation is firmware decode success, expected error-code reporting, and correct luma/chroma output placement for NV12 frames.
