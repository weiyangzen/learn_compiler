# Research: sources/linux/arch/powerpc/crypto/aes-gcm-p10-glue.c

## Purpose
Crypto API glue for the Power10 stitched AES-GCM implementation. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `vsx_begin`, `vsx_end`, `set_subkey`, `set_aad`, `gcmp10_init`, `finish_tag`, `set_authsize`, `p10_aes_gcm_setkey`; data structures such as `p10_aes_key`, `gcm_ctx`, `Hash_ctx`, `p10_aes_gcm_ctx`, `crypto_tfm`, `skcipher_walk`; macros/constants such as `PPC_ALIGN`, `GCM_IV_SIZE`, `RFC4106_NONCE_SIZE`. The include list shows direct coupling to `linux/unaligned.h`, `asm/simd.h`, `asm/switch_to.h`, `crypto/gcm.h`, `crypto/aes.h`, `crypto/algapi.h`. In Crypto API terms, the significant state is the per-transform context plus the algorithm descriptor structure that binds setkey and encrypt/decrypt callbacks.

## Control Flow
The implementation is organized around `vsx_begin`, `vsx_end`, `set_subkey`, `set_aad`, `gcmp10_init`, `finish_tag`. It typically validates keys or CPU state up front, then walks scatterlists or buffers block by block while handing the heavy lifting to assembly or SIMD helpers, and finally returns through the Crypto API request path.

## Dependencies
Direct source dependencies include `linux/unaligned.h`, `asm/simd.h`, `asm/switch_to.h`, `crypto/gcm.h`, `crypto/aes.h`, `crypto/algapi.h`, `crypto/b128ops.h`, `crypto/gf128mul.h`. Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
At runtime this code integrates through the Linux Crypto API algorithm descriptors and, where applicable, through assembly helpers that execute on Power-specific SIMD or crypto instructions.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC crypto objects is the first signal that the local contracts are consistent. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation. The presence of clear public helpers such as `vsx_begin`, `vsx_end`, `set_subkey`, `set_aad` also indicates what should appear in stack traces or symbol maps when this code is present.
