# Research: sources/linux/arch/sparc/crypto/camellia_asm.S

## Purpose
This implementation file provides architecture-specific runtime behavior for the referenced subsystem. The file itself describes the focus as: define CAMELLIA_6ROUNDS(KEY_BASE, I0, I1) \.

## Important APIs And Data Structures
Primary callable symbols include `camellia_sparc64_key_expand()`, `camellia_sparc64_crypt()`, `camellia_sparc64_load_keys()`, `camellia_sparc64_ecb_crypt_3_grand_rounds()`, `camellia_sparc64_ecb_crypt_4_grand_rounds()`, `camellia_sparc64_cbc_encrypt_3_grand_rounds()`, `camellia_sparc64_cbc_encrypt_4_grand_rounds()`, `camellia_sparc64_cbc_decrypt_3_grand_rounds()`, plus 1 more symbols. Important macros/constants include `CAMELLIA_6ROUNDS`, `CAMELLIA_6ROUNDS_FL_FLI`, `ROTL128`.

## Control Flow
Entry points in this file include `camellia_sparc64_key_expand()`, `camellia_sparc64_crypt()`, `camellia_sparc64_load_keys()`, `camellia_sparc64_ecb_crypt_3_grand_rounds()`, `camellia_sparc64_ecb_crypt_4_grand_rounds()`.

## Dependencies
Direct include dependencies: `linux/linkage.h`, `asm/opcodes.h`, `asm/visasm.h`.

## Integration Points
This implementation integrates through architecture callbacks, exported symbols, or crypto/MM hooks consumed elsewhere in the kernel.

## Risks
The code is architecture-specific and low level, so small mistakes can produce silent data corruption, boot failures, or hard-to-debug CPU state bugs. It manipulates hardware-visible state directly, which makes ordering rules and calling-context assumptions critical. Assembly paths are especially sensitive to ABI drift, register clobbering, and toolchain syntax changes.

## Test/Build Signals
Relevant signals include successful architecture compilation plus runtime behavior in the subsystem this file serves.
