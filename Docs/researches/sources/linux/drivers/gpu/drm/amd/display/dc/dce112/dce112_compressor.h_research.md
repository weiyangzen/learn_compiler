# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.h

## Purpose
This header defines the DCE112 compressor wrapper and declares the FBC/LPT control API implemented by `dce112_compressor.c`.

## Important APIs and Data Structures
- Defines `TO_DCE112_COMPRESSOR()` for converting a base `struct compressor` to `struct dce112_compressor`.
- Defines `struct dce112_compressor_reg_offsets` with DCP and DMIF offsets.
- Defines `struct dce112_compressor` with an embedded base compressor plus offsets.
- Declares create/construct/destroy, FBC power/enable/disable/status/invalidation/address programming, and LPT enable/disable/program/status APIs.

## Control Flow
The header has no executable control flow. It defines the API split between allocation/lifetime management, FBC operations, and LPT operations.

## Dependencies
- Includes the shared compressor base contract from `../inc/compressor.h`.
- API users need DC context, compressed-surface address/pitch parameter, and compressor option structures from the broader AMD DC code.

## Integration Points
- Included by DCE112 resource and compressor implementation code.
- The exported API is used by display resource setup and power-management logic to configure compression for eligible panels/streams.

## Risks
- The conversion macro assumes the input pointer is a valid embedded `struct compressor`; invalid pointers will corrupt container access.
- The header exposes low-level controls without sequencing guarantees; callers must keep FBC disabled while changing LPT state as required by the implementation comments.

## Test and Build Signals
- Build signal is successful type checking between this header and `dce112_compressor.c`.
- Runtime signal is proper allocation/destruction and state transition through the declared FBC/LPT APIs.
- No tests were run for this research pass.
