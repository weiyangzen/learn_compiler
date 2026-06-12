# Research: sources/linux/lib/crypto/sparc/aes_asm.S

## Purpose
This file implements SPARC64 AES opcode accelerated key expansion, single-block encryption/decryption, and ECB/CBC/CTR mode helpers.

## Important APIs/Data Structures
Assembly entry points include `aes_sparc64_key_expand`, `aes_sparc64_encrypt_128/192/256`, `aes_sparc64_decrypt_128/192/256`, key-loading helpers, `aes_sparc64_ecb_encrypt/decrypt_*`, `aes_sparc64_cbc_encrypt/decrypt_*`, and `aes_sparc64_ctr_crypt_*`.  Macro families encode AES round sequences for 128-, 192-, and 256-bit keys and one- or two-block processing.

## Control Flow
Key expansion branches by key length and emits expanded round keys using SPARC AES key expansion opcodes.  Single-block encrypt/decrypt routines load a block and the needed round keys into floating-point registers, apply the corresponding AES round macro sequence, and store the result.  Mode routines load keys once, then loop over blocks for ECB, chain IV/ciphertext for CBC, or increment and encrypt counters for CTR.

## Dependencies
It depends on Linux linkage macros, `asm/opcodes.h` AES opcode macros, and `asm/visasm.h` VIS/FPU entry and exit helpers.  C callers in `sparc/aes.h` handle feature detection and alignment before using these routines.

## Integration Points
The symbols are exported by `sparc/aes.h` and selected by the generic AES architecture hook.  Mode-level assembly helpers can serve higher-level AES mode implementations that want to avoid per-block C dispatch.

## Risks
This file is highly register- and offset-sensitive: round-key layout, key-size branches, IV updates, counter increments, and VIS entry/exit state must remain exact.  The routines assume valid SPARC crypto opcode support and correct caller alignment or bounce buffering.

## Test/Build Signals
SPARC64 builds with crypto opcode support validate assembly syntax and symbol linkage.  AES known-answer tests across 128/192/256-bit keys and ECB/CBC/CTR modes are the relevant runtime signals, including in-place and unaligned caller scenarios through the C wrapper.
