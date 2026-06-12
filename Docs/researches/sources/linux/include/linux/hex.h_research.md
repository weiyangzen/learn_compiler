# Research: sources/linux/include/linux/hex.h

## Purpose
This header declares hex encoding and decoding helpers used throughout the kernel.

## Important APIs/Data Structures
It exports lowercase and uppercase hex digit tables, macros to extract high/low nibble characters, inline helpers `hex_byte_pack()` and `hex_byte_pack_upper()`, and conversion functions `hex_to_bin()`, `hex2bin()`, `bin2hex()`, and `mac_pton()`.

## Control Flow
Encoding callers write two hex characters per byte through the inline packers or call `bin2hex()` for buffers. Decoding callers convert a character with `hex_to_bin()` or an even-length byte stream with `hex2bin()`. `mac_pton()` parses textual MAC addresses into six bytes.

## Dependencies
The header depends on Linux fixed-width types and size types.

## Integration Points
Subsystems use these helpers for sysfs/debugfs parsing, device identifiers, firmware strings, MAC addresses, and binary-to-text diagnostics.

## Risks
Callers must provision output buffers of at least two characters per byte for encoding. `hex2bin()` is marked `__must_check`; ignoring errors can accept malformed input. `mac_pton()` only succeeds for supported textual MAC syntax.

## Test/Build Signals
Build signals include inline users and exported conversion implementations. Runtime signals include correct lowercase/uppercase encoding, invalid character rejection, checked `hex2bin()` return handling, and MAC parsing success/failure cases.
