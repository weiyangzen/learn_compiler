# Research: sources/linux/crypto/aegis128-neon.c

## Purpose
This file is the architecture-aware wrapper around the AEGIS-128 NEON backend. It detects whether SIMD support is usable, tracks availability of hardware AES instructions, and invokes the inner NEON implementation inside kernel SIMD critical sections.

## Important APIs / Data Structures
- Global `aegis128_have_aes_insn` records whether runtime CPU feature detection found AES instructions.
- `crypto_aegis128_have_simd()` decides whether the SIMD backend can be advertised.
- Wrapper functions:
  - `crypto_aegis128_init_simd()`
  - `crypto_aegis128_update_simd()`
  - `crypto_aegis128_encrypt_chunk_simd()`
  - `crypto_aegis128_decrypt_chunk_simd()`
  - `crypto_aegis128_final_simd()`
- `scoped_ksimd()` is the key control primitive that brackets calls into the NEON inner code.

## Control Flow
- `crypto_aegis128_have_simd()` first checks for CPU AES support. If present, it marks `aegis128_have_aes_insn` and returns true. Otherwise it still returns true on `CONFIG_ARM64`, where the inner implementation can emulate the AES round with NEON.
- Each public wrapper simply enters a `scoped_ksimd()` region and forwards arguments to the matching `*_neon` routine from `aegis128-neon-inner.c`.
- The result is that all stateful vector work is centralized in the inner implementation while this file owns capability policy and SIMD-context discipline.

## Dependencies
- Depends on architecture feature detection headers and kernel SIMD helpers.
- Includes `aegis.h` for the public state/block types and `aegis-neon.h` for the inner function declarations.
- Consumed by `aegis128-core.c`.

## Integration Points
- Provides the runtime capability predicate used during `aegis128-core.c` module initialization and per-request fallback decisions.
- Supplies the SIMD hook implementations declared in `aegis.h`.
- Bridges generic algorithm code to the NEON inner implementation without leaking vector details upward.

## Risks
- Incorrect capability detection would either leave performance on the table or route execution into an unsupported SIMD path.
- `aegis128_have_aes_insn` is set as a side effect of the capability probe, so assumptions about probe timing matter.
- The wrapper assumes callers use it only when SIMD is both compiled in and allowed in current context.

## Test / Build Signals
- Only relevant when `CONFIG_CRYPTO_AEGIS128_SIMD` is enabled and the Makefile includes the NEON objects.
- `CONFIG_ARM64` is a build/runtime signal for the software-emulated AES-round fallback.
- Use of `scoped_ksimd()` indicates this code should be validated under contexts where SIMD availability can change.
