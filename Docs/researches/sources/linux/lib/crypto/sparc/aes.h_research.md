# Research: sources/linux/lib/crypto/sparc/aes.h

## Purpose
This header wires SPARC64 AES crypto opcodes into the generic AES library as architecture-specific key expansion and block encryption/decryption hooks.

## Important APIs/Data Structures
It defines `have_aes_opcodes`, exports the assembly symbols for key expansion, key loading, ECB, CBC, and CTR routines, and implements `aes_preparekey_arch()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, and `aes_mod_init_arch()`.  It uses `union aes_enckey_arch`, `union aes_invkey_arch`, `struct aes_enckey`, and `struct aes_key`.

## Control Flow
Key preparation checks the static key; accelerated mode aligns an unaligned raw key through a temporary buffer and calls `aes_sparc64_key_expand()`, while fallback calls `aes_expandkey_generic()`.  Encrypt/decrypt wrappers choose the 128/192/256-bit assembly routine based on `key->len` and bounce unaligned input/output through a local aligned buffer.  Init checks `HWCAP_SPARC_CRYPTO`, reads `%asr26`, and enables the static key when `CFR_AES` is set.

## Dependencies
It depends on SPARC FPU/VIS macros, opcode definitions, pstate support, ELF hardware capability bits, static branches, generic AES helpers, and assembly routines in `aes_asm.S`.

## Integration Points
The generic AES implementation includes this architecture header when SPARC64 AES acceleration is configured.  Exported assembly symbols are also available to mode-level users that can call the SPARC block/mode routines directly.

## Risks
Alignment handling is correctness-critical because assembly routines operate on `u32` block pointers.  `inv_k` is intentionally not populated on the accelerated path because decrypt assembly uses forward round keys; generic fallback still needs inverse keys.  Feature detection must prevent illegal instruction traps.

## Test/Build Signals
Build signals include successful SPARC64 assembly linkage and exported symbol resolution.  AES known-answer tests and AES-CBC-MAC/CMAC tests indirectly validate block encryption and mode behavior on hardware with crypto opcodes.
