# Research: sources/linux/lib/crc/x86/crc-pclmul-template.h

## Purpose
This header centralizes the C-side dispatch glue for x86 CRC implementations backed by PCLMULQDQ, VPCLMULQDQ AVX2, and VPCLMULQDQ AVX-512 assembly routines. It lets individual CRC front ends declare a consistent function family, gate SIMD use, and enter/leave kernel FPU state around accelerated CRC calls.

## Important APIs/data structures
`DECLARE_CRC_PCLMUL_FUNCS(prefix, crc_t)` declares the SSE, AVX2, and AVX-512 functions for one CRC family and defines a static call initialized to the SSE implementation. `have_vpclmul()` checks VPCLMULQDQ, AVX2, and YMM xstate availability. `have_avx512()` checks AVX512BW, AVX512VL, no `X86_FEATURE_PREFER_YMM`, and AVX-512 xstate. `CRC_PCLMUL(...)` is the dispatch macro used by arch CRC wrappers.

## Control flow
Callers pass the current CRC, buffer pointer, length, function prefix, constants object, and a static key. `CRC_PCLMUL` returns only when `len >= 16`, the feature static branch is enabled, and `irq_fpu_usable()` is true. It chooses `fold_across_128_bits_consts`, enters `kernel_fpu_begin()`, invokes the static call, leaves FPU state, and returns the CRC to the caller.

## Dependencies
The header depends on x86 CPU feature tests, kernel SIMD/FPU helpers, Linux static calls, static keys supplied by callers, and `crc-pclmul-consts.h` constant layouts.

## Integration points
`crc-t10dif.h`, `crc32.h`, and `crc64.h` include this file to expose optimized arch implementations while preserving generic fallbacks.

## Risks
Misconfigured xstate checks could execute vector code without available register state. The 16-byte cutoff is a performance policy embedded in a macro, so changes affect all PCLMUL-backed CRC users. Static call names must match assembly-generated symbol names.

## Test/build signals
Successful build requires the matching assembly template instantiations and constants. Runtime evidence comes from CPU feature-gated CRC self-tests or consumers comparing results against generic CRC implementations on short and long inputs.
