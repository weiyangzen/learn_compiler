# Research: sources/linux/lib/crc/x86/crc64.h

## Purpose
This header supplies x86 accelerated CRC64 hooks using PCLMUL/VPCLMUL vector implementations. It covers both big-endian CRC64 and the reflected NVMe CRC64 variant.

## Important APIs/data structures
`crc64_be_arch()` and `crc64_nvme_arch()` are inline arch hooks. `crc64_mod_init_arch()` initializes feature state. `DECLARE_CRC_PCLMUL_FUNCS(crc64_msb, u64)` and `DECLARE_CRC_PCLMUL_FUNCS(crc64_lsb, u64)` declare the assembly implementations and their static calls. A `have_pclmulqdq` static key gates the fast paths.

## Control flow
Both arch hooks call `CRC_PCLMUL` with the correct function prefix and constants. If the macro does not return through the optimized path, `crc64_be_arch()` falls back to `crc64_be_generic()` and `crc64_nvme_arch()` falls back to `crc64_nvme_generic()`. Initialization enables PCLMUL and upgrades static calls to AVX-512 or AVX2 VPCLMUL when supported.

## Dependencies
The file depends on `crc-pclmul-template.h`, CRC64 polynomial constants, CPU feature detection, static branches, static calls, and generic CRC64 fallback functions.

## Integration points
It integrates with `crc64-pclmul.S`, which provides the `crc64_msb_*` and `crc64_lsb_*` symbols. Generic CRC64 code consumes the arch hook names when this header is included.

## Risks
The two CRC64 variants use different bit order and different polynomial constants; accidental cross-use would produce plausible but wrong checksums. SIMD availability and static call updates must remain synchronized with actual assembly support.

## Test/build signals
Build requires all generated CRC64 assembly symbols. Tests should cover both CRC64 variants against generic code, including lengths below the 16-byte fast-path minimum and large inputs that exercise AVX2/AVX-512 dispatch.
