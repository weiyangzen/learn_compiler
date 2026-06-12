# Research: sources/linux/arch/sparc/crypto/camellia_glue.c

## Purpose
This implementation file provides architecture-specific runtime behavior for the referenced subsystem. The file itself describes the focus as: Glue code for CAMELLIA encryption optimized for sparc64 crypto opcodes..

## Important APIs And Data Structures
Primary callable symbols include `camellia_set_key()`, `camellia_set_key_skcipher()`, `camellia_encrypt()`, `camellia_decrypt()`, `__ecb_crypt()`, `ecb_encrypt()`, `ecb_decrypt()`, `cbc_encrypt()`, plus 4 more symbols. Externally declared helpers or entry points include `camellia_sparc64_key_expand()`, `camellia_set_key()`, `camellia_sparc64_crypt()`, `camellia_sparc64_load_keys()`, `ecb_crypt_op()`, `__ecb_crypt()`, `cbc_crypt_op()`, `__volatile__()`. Named data structures exposed or defined here include `struct camellia_sparc64_ctx`, `struct crypto_skcipher`, `struct skcipher_walk`. Important macros/constants include `pr_fmt`, `CAMELLIA_MIN_KEY_SIZE`, `CAMELLIA_MAX_KEY_SIZE`, `CAMELLIA_BLOCK_SIZE`, `CAMELLIA_TABLE_BYTE_LEN`. Notable helper calls made from this file include `pr_fmt()`, `camellia_sparc64_key_expand()`, `camellia_set_key()`, `crypto_tfm_ctx()`, `camellia_set_key_skcipher()`, `crypto_skcipher_tfm()`, `camellia_sparc64_crypt()`, `camellia_encrypt()`, plus 29 additional callees.

## Control Flow
Entry points in this file include `camellia_set_key()`, `camellia_set_key_skcipher()`, `camellia_encrypt()`, `camellia_decrypt()`, `__ecb_crypt()`. Those entry points coordinate with helper routines such as `pr_fmt()`, `camellia_sparc64_key_expand()`, `camellia_set_key()`, `crypto_tfm_ctx()`, `camellia_set_key_skcipher()`, `crypto_skcipher_tfm()`. The implementation includes iterative logic, typically to walk buffers, page ranges, or key schedule state. Branches guard architecture mode, fault conditions, key size selection, or fallback behavior. Most paths terminate by returning status or by finishing a low-level side effect such as updating hardware-visible state.

## Dependencies
Direct include dependencies: `linux/crypto.h`, `linux/init.h`, `linux/module.h`, `linux/mm.h`, `linux/types.h`, `crypto/algapi.h`, `crypto/internal/skcipher.h`, `asm/fpumacro.h`, `asm/opcodes.h`, `asm/pstate.h`, plus 2 more headers.

## Integration Points
This implementation integrates through architecture callbacks, exported symbols, or crypto/MM hooks consumed elsewhere in the kernel.

## Risks
The code is architecture-specific and low level, so small mistakes can produce silent data corruption, boot failures, or hard-to-debug CPU state bugs. It manipulates hardware-visible state directly, which makes ordering rules and calling-context assumptions critical.

## Test/Build Signals
Relevant signals include successful architecture compilation plus runtime behavior in the subsystem this file serves. Module metadata and registration paths provide additional build-time and load-time checks.
