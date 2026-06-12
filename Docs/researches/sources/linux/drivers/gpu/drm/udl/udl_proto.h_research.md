# Research: sources/linux/drivers/gpu/drm/udl/udl_proto.h

## Purpose
Defines DisplayLink USB bulk protocol command bytes and video register constants used by UDL modeset and transfer code.

## Important APIs and Data Structures
Constants include bulk message prefix, raw/RLE/copy commands for 8-bit and 16-bit modes, display timing registers, blanking modes, base-address registers, base-address masks, and video-register lock/unlock values.

## Control Flow
No executable flow is present. Command encoders in `udl_modeset.c` and `udl_transfer.c` consume these constants to construct USB payloads.

## Dependencies
Depends on Linux bit macros for base-address masks.

## Integration Points
Included by `udl_modeset.c` for register programming and `udl_transfer.c` for compressed pixel commands.

## Risks
Protocol constants are hardware contract values; incorrect changes can blank displays or corrupt uploads. Register endianness and LFSR-coded timing values must align with encoders.

## Test and Build Signals
Signals include successful compilation of UDL command builders and runtime display operation with correct timing, blanking, and pixel transfers.
