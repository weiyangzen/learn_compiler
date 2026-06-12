# Research: sources/linux/arch/powerpc/crypto/aes_cbc.c

## Purpose
VMX-backed AES-CBC mode registration and walk logic for Power8-class systems. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `p8_aes_cbc_init`, `p8_aes_cbc_exit`, `p8_aes_cbc_setkey`, `p8_aes_cbc_crypt`, `p8_aes_cbc_encrypt`, `p8_aes_cbc_decrypt`; data structures such as `p8_aes_cbc_ctx`, `crypto_skcipher`, `p8_aes_key`, `skcipher_walk`, `skcipher_request`, `skcipher_alg`. The include list shows direct coupling to `asm/simd.h`, `asm/switch_to.h`, `crypto/aes.h`, `crypto/internal/simd.h`, `crypto/internal/skcipher.h`, `linux/err.h`. In Crypto API terms, the significant state is the per-transform context plus the algorithm descriptor structure that binds setkey and encrypt/decrypt callbacks.

## Control Flow
The implementation is organized around `p8_aes_cbc_init`, `p8_aes_cbc_exit`, `p8_aes_cbc_setkey`, `p8_aes_cbc_crypt`, `p8_aes_cbc_encrypt`, `p8_aes_cbc_decrypt`. It typically validates keys or CPU state up front, then walks scatterlists or buffers block by block while handing the heavy lifting to assembly or SIMD helpers, and finally returns through the Crypto API request path.

## Dependencies
Direct source dependencies include `asm/simd.h`, `asm/switch_to.h`, `crypto/aes.h`, `crypto/internal/simd.h`, `crypto/internal/skcipher.h`, `linux/err.h`, `linux/kernel.h`, `linux/module.h`. Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
At runtime this code integrates through the Linux Crypto API algorithm descriptors and, where applicable, through assembly helpers that execute on Power-specific SIMD or crypto instructions.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC crypto objects is the first signal that the local contracts are consistent. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation. The presence of clear public helpers such as `p8_aes_cbc_init`, `p8_aes_cbc_exit`, `p8_aes_cbc_setkey`, `p8_aes_cbc_crypt` also indicates what should appear in stack traces or symbol maps when this code is present.
