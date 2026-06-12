# Research: sources/linux/arch/riscv/crypto/sm4-riscv64-zvksed-zvkb.S

## Purpose
This assembly file implements accelerated SM4 key expansion and single-block encryption/decryption using RISC-V vector crypto instructions.

## Important APIs/data structures
It exports `sm4_expandkey_zvksed_zvkb` and `sm4_crypt_zvksed_zvkb`. The file also defines the constant `FAMILY_KEY` in `.rodata`, which holds the SM4 FK constants used during key schedule generation.

## Control flow
`sm4_expandkey_zvksed_zvkb` loads the user key, byte-swaps it into the expected lane order, XORs it with `FAMILY_KEY`, then iterates eight times with `vsm4k.vi`, storing round keys forward into `rkey_enc` and reverse into `rkey_dec`. `sm4_crypt_zvksed_zvkb` loads one block, byte-swaps it, applies eight rounds of `vsm4r.vs` using successive round-key groups, then stores the result in reversed element order.

## Dependencies
It depends on RV64 vector support with `Zvksed` and `Zvkb`, plus Linux linkage macros.

## Integration points
`sm4-riscv64-glue.c` calls these entry points when SIMD is usable and the CPU advertises the required extensions.

## Risks
The code assumes specific byte-order conversions at entry and exit, so endianness mistakes would produce fully incorrect but non-crashing results. Since encryption and decryption both use the same block helper with different round-key orderings, key schedule correctness is central.

## Test/build signals
Signals are correct assembly, correct key schedule generation, and passing SM4 known-answer tests for both encryption and decryption.
