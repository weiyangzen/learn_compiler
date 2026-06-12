# Research: sources/linux/arch/arm64/crypto/sm4-ce-core.S

## Purpose
This is the main arm64 Crypto Extension implementation for SM4 block and mode primitives. It contains key expansion, block encryption, bulk ECB/CBC/CTR/XTS processing, ciphertext stealing helpers, and MAC update primitives shared by the higher-level glue code.

## Important APIs/Data Structures
- Exported symbols include `sm4_ce_expand_key`, `sm4_ce_crypt_block`, `sm4_ce_crypt`, `sm4_ce_cbc_enc`, `sm4_ce_cbc_dec`, `sm4_ce_cbc_cts_enc`, `sm4_ce_cbc_cts_dec`, `sm4_ce_ctr_enc`, `sm4_ce_xts_enc`, `sm4_ce_xts_dec`, and `sm4_ce_mac_update`.
- `sm4e` and `sm4ekey` macros encode the architectural SM4 encrypt and key-schedule instructions.
- Shared macros from `sm4-ce-asm.h` provide the unrolled round bodies.
- `RIV`, `RMAC`, and `RMASK` carry per-mode state such as IVs, tweak masks, or MAC accumulators.

## Control Flow
- `sm4_ce_expand_key` loads the user key and constant tables, executes the key-schedule instruction chain, stores encryption keys, then writes decryption keys in reversed byte order.
- `sm4_ce_crypt` is the bulk ECB worker, handling eight-block, four-block, and one-block tails.
- CBC encrypt chains ciphertext directly through `RIV`; CBC decrypt loads ciphertext in batches, decrypts, XORs with the previous ciphertext/IV, and writes the next IV back.
- `sm4_ce_cbc_cts_enc` and `sm4_ce_cbc_cts_dec` implement ciphertext stealing using permutation tables and overlapping loads/stores for the final partial block pair.
- `sm4_ce_ctr_enc` synthesizes counters, encrypts them in vector batches, XORs with payload, and stores the incremented counter.
- `sm4_ce_xts_enc` and `sm4_ce_xts_dec` optionally derive the first tweak, process full blocks with GF(2^128) tweak doubling, and handle final ciphertext stealing when the length is not block aligned.
- `sm4_ce_mac_update` maintains CBC-MAC style state with configurable encrypt-before and encrypt-after behavior so CMAC/XCBC/CBC-MAC glue can reuse it.

## Dependencies
- Includes `linux/linkage.h`, `asm/assembler.h`, and `sm4-ce-asm.h`.
- Requires arm64 SM4 Crypto Extension instructions and the constant tables supplied by `crypto/sm4.h` callers.

## Integration Points
- This file is the core backend for `sm4-ce-glue.c`, `sm4-ce-ccm-glue.c`, and `sm4-ce-gcm-glue.c`.
- Exported symbols `sm4_ce_expand_key`, `sm4_ce_crypt_block`, and `sm4_ce_cbc_enc` are also declared in `sm4-ce.h` and exported to other translation units.
- The key-schedule layout here defines the ABI for every CE-based SM4 mode.

## Risks
- The file packs many modes into one assembly unit, so a shared macro change can break multiple algorithms at once.
- XTS and CBC-CTS logic are especially maintenance-sensitive because they mix overlapping memory operations with stateful IV/tweak evolution.
- `sm4_ce_mac_update` is parameterized for several MAC constructions; incorrect glue-side flags would yield subtly wrong authentication results.
- All public entry points assume callers already own SIMD context.

## Test/Build Signals
- Successful linkage against multiple C glue files is a strong build-time signal that symbol names and prototypes still match.
- Runtime correctness is covered indirectly through the registered SM4 skcipher, shash, CCM, and GCM algorithms.
- `module_cpu_feature_match(SM4, ...)` in the glue modules ensures these routines only run on compatible hardware.
