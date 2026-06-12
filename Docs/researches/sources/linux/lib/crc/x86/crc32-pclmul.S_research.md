# Research: sources/linux/lib/crc/x86/crc32-pclmul.S

## Purpose
This source instantiates shared x86 PCLMUL CRC assembly for 32-bit least-significant-bit-first CRCs. It provides the vector folding functions used by CRC32 little-endian and by the CRC32C AVX-512 long-buffer path.

## Important APIs/data structures
`DEFINE_CRC_PCLMUL_FUNCS(crc32_lsb, /* bits= */ 32, /* lsb= */ 1)` emits the `crc32_lsb_pclmul_sse`, `crc32_lsb_vpclmul_avx2`, and `crc32_lsb_vpclmul_avx512` symbols expected by `DECLARE_CRC_PCLMUL_FUNCS(crc32_lsb, u32)`.

## Control flow
This file delegates all actual assembly control flow to `crc-pclmul-template.S`. The instantiation parameters select a 32-bit CRC width and reflected/LSB-first layout, allowing the same template to fold data and reduce the product for 32-bit CRC polynomials.

## Dependencies
It depends on the CRC PCLMUL assembly template and x86 vector instruction support selected at runtime by the C dispatch layer. The constants are supplied by `crc32.h` through the constants table selected for CRC32 or CRC32C.

## Integration points
`crc32.h` declares these symbols, sets up the static call, and dispatches to them for `crc32_le_arch()` and the AVX-512 CRC32C long-buffer case.

## Risks
The source is parameter-sensitive. A wrong width or bit-order parameter would affect both CRC32 and CRC32C callers that reuse the `crc32_lsb` folding function with different constants. The generated symbols also need to remain compatible with kernel FPU entry constraints.

## Test/build signals
The object must assemble with `crc-pclmul-template.S`. Runtime tests should verify CRC32 little-endian and CRC32C values against generic paths across short, cutoff, and large lengths on machines with and without VPCLMUL/AVX-512.
