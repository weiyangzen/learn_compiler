# Research: sources/linux/arch/arm64/include/asm/checksum.h

## Purpose
Supplies arm64 checksum fast paths for IPv6 pseudo-header checksums, checksum folding, and IPv4 header checksumming.

## Important APIs/Data Structures
- Functions and entry points: `csum_fold`, `ip_fast_csum`, `csum_ipv6_magic`, `do_csum`.
- Important macros/constants: `__ASM_CHECKSUM_H`, `_HAVE_ARCH_IPV6_CSUM`, `csum_fold`, `ip_fast_csum`, `do_csum`.

## Control Flow
The inline checksum flow uses wide loads and rotates/adds to reduce the header sum quickly, then folds the result with `csum_fold()`. Larger or generic checksum work falls through to externally implemented helpers and the generic checksum layer.

## Dependencies
- Direct header dependencies: `<linux/in6.h>`, `<asm-generic/checksum.h>`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Networking code reaches this through generic checksum APIs when building or validating IP headers on arm64.

## Risks
Checksum routines are performance-critical and correctness-critical; a small arithmetic or aliasing bug can corrupt packets silently.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
