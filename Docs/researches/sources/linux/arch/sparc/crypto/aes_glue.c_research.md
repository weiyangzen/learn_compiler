# Research: sources/linux/arch/sparc/crypto/aes_glue.c

## Purpose
This implementation file provides architecture-specific runtime behavior for the referenced subsystem. The file itself describes the focus as: Glue code for AES encryption optimized for sparc64 crypto opcodes..

## Important APIs And Data Structures
Primary callable symbols include `aes_set_key_skcipher()`, `ecb_encrypt()`, `ecb_decrypt()`, `cbc_encrypt()`, `cbc_decrypt()`, `ctr_crypt_final()`, `ctr_crypt()`, `sparc64_has_aes_opcode()`, plus 2 more symbols. Externally declared helpers or entry points include `__volatile__()`, `crypto_register_skciphers()`. Named data structures exposed or defined here include `struct aes_ops`, `struct crypto_sparc64_aes_ctx`, `struct crypto_skcipher`, `struct skcipher_walk`. Important macros/constants include `pr_fmt`. Notable helper calls made from this file include `pr_fmt()`, `void()`, `aes_set_key_skcipher()`, `crypto_skcipher_ctx()`, `aes_sparc64_key_expand()`, `ecb_encrypt()`, `crypto_skcipher_reqtfm()`, `skcipher_walk_virt()`, plus 25 additional callees.

## Control Flow
Entry points in this file include `aes_set_key_skcipher()`, `ecb_encrypt()`, `ecb_decrypt()`, `cbc_encrypt()`, `cbc_decrypt()`. Those entry points coordinate with helper routines such as `pr_fmt()`, `void()`, `aes_set_key_skcipher()`, `crypto_skcipher_ctx()`, `aes_sparc64_key_expand()`, `ecb_encrypt()`. The implementation includes iterative logic, typically to walk buffers, page ranges, or key schedule state. Branches guard architecture mode, fault conditions, key size selection, or fallback behavior. A `switch` is used to dispatch by mode or key size. Most paths terminate by returning status or by finishing a low-level side effect such as updating hardware-visible state.

## Dependencies
Direct include dependencies: `linux/crypto.h`, `linux/init.h`, `linux/module.h`, `linux/mm.h`, `linux/types.h`, `crypto/algapi.h`, `crypto/aes.h`, `crypto/internal/skcipher.h`, `asm/fpumacro.h`, `asm/opcodes.h`, plus 3 more headers.

## Integration Points
This implementation integrates through architecture callbacks, exported symbols, or crypto/MM hooks consumed elsewhere in the kernel.

## Risks
The code is architecture-specific and low level, so small mistakes can produce silent data corruption, boot failures, or hard-to-debug CPU state bugs. It manipulates hardware-visible state directly, which makes ordering rules and calling-context assumptions critical.

## Test/Build Signals
Relevant signals include successful architecture compilation plus runtime behavior in the subsystem this file serves. Module metadata and registration paths provide additional build-time and load-time checks.
