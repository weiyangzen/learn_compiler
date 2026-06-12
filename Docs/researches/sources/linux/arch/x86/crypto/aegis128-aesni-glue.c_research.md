# Research: sources/linux/arch/x86/crypto/aegis128-aesni-glue.c

## Purpose
This file is the Linux crypto-API glue layer for the AES-NI/SSE4.1 AEGIS-128 implementation. It wraps the assembly primitives in an `aead_alg`, manages keys and auth sizes, walks scatterlists, and handles FPU context management around SIMD code.

## Important APIs/Data Structures
- Local state types: `struct aegis_block`, `struct aegis_state`, `struct aegis_ctx`.
- Assembly hooks: `aegis128_aesni_init/ad/enc/dec/enc_tail/dec_tail/final`.
- Core helpers: `crypto_aegis128_aesni_process_ad()`, `crypto_aegis128_aesni_crypt()`, `crypto_aegis128_aesni_setkey()`, `crypto_aegis128_aesni_setauthsize()`, `crypto_aegis128_aesni_encrypt()`, `crypto_aegis128_aesni_decrypt()`.
- Registration object: `crypto_aegis128_aesni_alg`.

## Control Flow
Module init checks for SSE4.1, AES-NI, and xsave support before registering the AEAD. Encryption/decryption begins with a `skcipher_walk`, enters kernel FPU context, initializes the AEGIS state from the key and IV, absorbs associated data from the source scatterlist, processes full and tail payload blocks through the assembly routines, then finalizes the computed tag. Encryption appends the tag to the destination scatterlist; decryption extracts the transmitted tag, runs the decrypt path, and returns `-EBADMSG` if the computed tag differs.

## Dependencies
- Linux crypto internals: `crypto/internal/aead.h`, `skcipher_walk`, `scatterwalk_*`.
- x86 FPU API: `kernel_fpu_begin()` / `kernel_fpu_end()`.
- CPU feature detection via `boot_cpu_has()` and `cpu_has_xfeatures()`.

## Integration Points
- Registers driver names `aegis128` and `aegis128-aesni` with the kernel crypto API.
- Binds directly to the assembly implementation file via `asmlinkage` declarations.
- Kbuild combines this file and `aegis128-aesni-asm.S` into one object when `CONFIG_CRYPTO_AEGIS128_AESNI_SSE2` is enabled.

## Risks
- FPU context handling must bracket all SIMD use correctly; missing begin/end calls can corrupt task state.
- The auth-tag check uses zeroized comparison semantics from the assembly finalizer; any change to that contract breaks decryption authentication.
- Scatterlist walking and partial-block handling rely on the assembly tail routines matching the glue’s buffering assumptions.

## Test/Build Signals
- Build signal is successful module/object registration under the relevant config.
- Runtime signals include AEAD registration and correct encryption/decryption/tag rejection behavior.
- Unsupported CPUs fail cleanly with `-ENODEV` at module init.
