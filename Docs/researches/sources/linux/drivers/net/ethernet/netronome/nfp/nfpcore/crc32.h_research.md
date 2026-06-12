# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/crc32.h

## Purpose
Provides inline POSIX CRC32 helpers for NFP core code. POSIX CRC32 is used for NFP resource keys according to the resource API comments.

## Important APIs/Data Structures
- `crc32_posix_end(u32 crc, size_t total_len)` finalizes a running big-endian CRC32 by extending it with the encoded total length and inverting the result.
- `crc32_posix(const void *buff, size_t len)` computes a complete POSIX CRC32 over a buffer.

## Control Flow
`crc32_posix_end()` loops over the length value one byte at a time, least-significant byte first, feeding those bytes into `crc32_be()`, then returns the bitwise inverse. `crc32_posix()` is a convenience wrapper over `crc32_be(0, buff, len)` plus finalization.

## Dependencies
Includes Linux `crc32.h` for `crc32_be()`.

## Integration Points
NFP resource handling identifies resources by CRC32-POSIX of eight-byte names. This helper supports consistent key generation for resource table lookup and acquisition.

## Risks
The length-extension and final inversion are part of the POSIX variant; replacing it with plain CRC32 would break resource identity. The byte order of the length loop is observable in generated keys.

## Test/Build Signals
Build signals are limited to inline compilation. Runtime or unit validation should compare known resource-name CRC values and ensure resource table lookup succeeds for constants such as `vnic.p0`, `nfp.info`, and `nfp.sp`.
