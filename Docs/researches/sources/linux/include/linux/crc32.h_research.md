# Research: sources/linux/include/linux/crc32.h

## Purpose
This header declares CRC-32, big-endian CRC-32, and CRC-32C helpers plus optimization reporting and Ethernet CRC convenience macros.

## Important APIs/data structures
APIs include `crc32_le()`, inline `crc32()`, `crc32_be()`, `crc32c()`, and `crc32_optimizations()`. Optimization bits report accelerated `crc32_le`, `crc32_be`, or `crc32c`. Macros `ether_crc` and `ether_crc_le` compute Ethernet-style CRCs.

## Control flow
Callers pass an initial CRC, buffer pointer, and length to update functions. Inline `crc32()` aliases little-endian CRC. Optimization reporting is available only when the self-test/static-call option is enabled; otherwise it returns zero.

## Dependencies
It depends on bit operations and bit reversal support for Ethernet CRC macros, plus kernel integer types.

## Integration points
This header integrates networking, filesystems, storage, compression, crypto-adjacent code, and architecture-specific CRC acceleration.

## Risks
CRC-32 and CRC-32C use different polynomials; using the wrong helper silently breaks interoperability. Endian-specific helpers must match protocol bit ordering. Optimization flags are informational and may be zero on valid non-accelerated builds.

## Test/build signals
Known-answer vectors for CRC-32 LE/BE, CRC-32C, and Ethernet CRC are key. Build signals include accelerated and generic CRC configurations plus optional self-test support.
