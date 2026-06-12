# Research: sources/linux/lib/crc/x86/crc32.h

## Purpose
This header provides x86-specific CRC32 and CRC32C acceleration. It combines PCLMUL/VPCLMUL vector CRC folding for CRC32 little-endian with SSE4.2 `crc32` instructions and a PCLMUL three-way combiner for CRC32C.

## Important APIs/data structures
`crc32_le_arch()` is the accelerated CRC32 little-endian hook. `crc32c_arch()` is the accelerated CRC32C hook. `crc32_mod_init_arch()` initializes CPU feature static keys and static calls. `crc32_optimizations_arch()` reports enabled optimizations. Static keys include `have_crc32`, `have_pclmulqdq`, and `have_vpclmul_avx512`. `CRC32C_PCLMUL_BREAKEVEN` is 512 bytes.

## Control flow
CRC32 little-endian first tries `CRC_PCLMUL`; on rejection it calls `crc32_le_base()`. CRC32C first requires SSE4.2 CRC32 support. For x86_64 buffers at least 512 bytes with PCLMUL and usable FPU state, it enters the FPU section and chooses AVX-512 VPCLMUL when enabled or `crc32c_x86_3way()` otherwise. Shorter or unsuitable cases use inline `crc32q/l/w/b` instructions over native words and tail bytes.

## Dependencies
The file depends on CPU feature flags, static branches, static calls, `crc-pclmul-template.h`, `crc32_lsb_*` assembly functions, and `crc32c_x86_3way()` from `crc32c-3way.S`.

## Integration points
It plugs into the generic Linux CRC32 library through arch hook names and reports optimization bits for higher-level introspection.

## Risks
Inline assembly reads unaligned typed pointers, so architecture assumptions matter. Long-buffer dispatch must maintain FPU begin/end pairing. The AVX-512 selection intentionally avoids CPUs with `X86_FEATURE_PREFER_YMM`; changing that policy may regress performance.

## Test/build signals
Build requires the matching assembly symbols. Tests should compare CRC32, CRC32C, big-endian fallback behavior, and optimization reporting on CPUs with no SSE4.2, SSE4.2 only, PCLMUL, AVX2 VPCLMUL, and AVX-512 VPCLMUL.
