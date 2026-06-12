# Research: sources/linux/arch/x86/crypto/aria_gfni_avx512_glue.c

## Purpose
This file exposes the 64-way AVX512/GFNI ARIA implementation to the Linux skcipher layer. It also composes lower-width 32-way and 16-way GFNI kernels into the same runtime dispatch table so one module can handle large and medium chunks efficiently.

## Important APIs/Data Structures
- Assembly hooks: `aria_gfni_avx512_encrypt_64way`, `aria_gfni_avx512_decrypt_64way`, `aria_gfni_avx512_ctr_crypt_64way`.
- `struct aria_avx512_request_ctx` provides a 64-way keystream scratch buffer sized by `ARIA_GFNI_AVX512_PARALLEL_BLOCK_SIZE`.
- `static struct aria_avx_ops aria_ops` stores 16-way, 32-way, and 64-way callback sets.
- Registered skciphers: `ecb(aria)` / `ecb-aria-avx512` and `ctr(aria)` / `ctr-aria-avx512`.

## Control Flow
- Init checks `AVX`, `AVX2`, `AVX512F`, `AVX512VL`, `GFNI`, and `OSXSAVE`, then verifies XSTATE support for AVX512 before enabling the module.
- The dispatch table is populated entirely with GFNI-capable implementations: 16-way from the AVX object, 32-way from the AVX2 object, and 64-way from this module's assembly file.
- ECB walks prefer 64-way blocks, then 32-way, then 16-way, then scalar fallback.
- CTR mode mirrors that layering, wrapping each vector call in FPU protection and using scalar ARIA encryption for the remaining full or partial blocks.

## Dependencies
- Includes `crypto/aria.h`, `ecb_cbc_helpers.h`, and `aria-avx.h`.
- Depends on lower-width GFNI symbol availability from the AVX and AVX2 ARIA objects.
- Uses generic ARIA context, scalar helpers, and skcipher walk infrastructure from the core crypto subsystem.

## Integration Points
- Registers through `crypto_register_skciphers`.
- Relies on `struct aria_ctx` for key material while abstracting width-specific execution behind `struct aria_avx_ops`.
- Its runtime dispatch hierarchy makes it the top-level ARIA acceleration module for hardware with full AVX512/GFNI support.

## Risks
- This module assumes all lower-width GFNI symbols are present; partial build configurations would break linkage.
- CTR mode spans three vector widths plus scalar fallback, so IV progression bugs could hide in transition points.
- AVX512 state handling is expensive and strict; misuse outside `kernel_fpu_begin()` would be unsafe.

## Test/Build Signals
- Driver priority `600` marks it as the preferred ARIA implementation on capable machines.
- The AVX512 xfeature check is stricter than the AVX/AVX2 modules, reflecting the kernel's requirement for enabled extended state, not just CPUID support.
- The file's algorithm names and width constants align with the shared ARIA header, validating the intended dispatch layering.
