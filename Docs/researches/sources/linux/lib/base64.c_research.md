# Research: sources/linux/lib/base64.c

## Purpose
`base64.c` implements kernel Base64 encoding and decoding for standard, URL-safe, and IMAP variants, with optional padding support.

## Important APIs and Data Structures
- Exported APIs: `base64_encode()` and `base64_decode()`.
- Variant tables: `base64_tables[BASE64_STD|BASE64_URLSAFE|BASE64_IMAP]`.
- Reverse lookup tables: `base64_rev_maps` generated at compile time by macros.

## Control Flow
Encoding consumes complete three-byte groups into four Base64 characters, then handles one- or two-byte tails with optional `=` padding. Decoding consumes four-character groups through the reverse map, handles padded tails only in the final quantum, and supports unpadded two- or three-character tails when `padding` is false.

## Dependencies
The file depends on `linux/base64.h` for `enum base64_variant`, fixed-width integer types, export support, and basic kernel helpers such as `unlikely()`.

## Integration Points
Kernel subsystems needing textual binary encoding can call these helpers directly. Callers are responsible for allocating a destination buffer large enough for the chosen padding mode and for passing a valid variant.

## Risks
- There is no explicit bounds check on `variant`; invalid enum values index static tables out of bounds.
- The decoder returns `-1` rather than a kernel `-errno`, so callers must not treat the return as standard errno.
- Destination buffer sizing is entirely caller-managed.
- Invalid high-bit input bytes are handled by the reverse map, but signed intermediate values make validation dependent on negative-value checks.

## Test/Build Signals
- Round-trip tests should cover all variants, padded and unpadded modes, empty input, one- and two-byte tails, invalid characters, invalid padding, and truncated input.
- Build should confirm `BASE64_*` enum values match the table indexes.
