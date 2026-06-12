# Research: sources/linux/arch/powerpc/crypto/aes-spe-glue.c

## Purpose
Crypto API glue for SPE-accelerated AES ECB/CBC/CTR/XTS implementations. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API.

## Important APIs/Data Structures
Important surfaced elements are entry points/helpers such as `spe_begin`, `spe_end`, `ppc_aes_setkey_skcipher`, `ppc_xts_setkey`, `ppc_ecb_crypt`, `ppc_ecb_encrypt`, `ppc_ecb_decrypt`, `ppc_cbc_crypt`; data structures such as `ppc_aes_ctx`, `ppc_xts_ctx`, `crypto_skcipher`, `skcipher_walk`, `skcipher_request`; macros/constants such as `MAX_BYTES`. The include list shows direct coupling to `crypto/aes.h`, `linux/module.h`, `linux/init.h`, `linux/types.h`, `linux/errno.h`, `linux/crypto.h`. In Crypto API terms, the significant state is the per-transform context plus the algorithm descriptor structure that binds setkey and encrypt/decrypt callbacks.

## Control Flow
The implementation is organized around `spe_begin`, `spe_end`, `ppc_aes_setkey_skcipher`, `ppc_xts_setkey`, `ppc_ecb_crypt`, `ppc_ecb_encrypt`. It typically validates keys or CPU state up front, then walks scatterlists or buffers block by block while handing the heavy lifting to assembly or SIMD helpers, and finally returns through the Crypto API request path.

## Dependencies
Direct source dependencies include `crypto/aes.h`, `linux/module.h`, `linux/init.h`, `linux/types.h`, `linux/errno.h`, `linux/crypto.h`, `asm/byteorder.h`, `asm/switch_to.h`. Crypto-side dependencies include the Linux Crypto API, CPU feature enablement, and any required SIMD context-management helpers.

## Integration Points
At runtime this code integrates through the Linux Crypto API algorithm descriptors and, where applicable, through assembly helpers that execute on Power-specific SIMD or crypto instructions.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes.

## Test/Build Signals
A clean compile and link of the surrounding PowerPC crypto objects is the first signal that the local contracts are consistent. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation. The presence of clear public helpers such as `spe_begin`, `spe_end`, `ppc_aes_setkey_skcipher`, `ppc_xts_setkey` also indicates what should appear in stack traces or symbol maps when this code is present.
