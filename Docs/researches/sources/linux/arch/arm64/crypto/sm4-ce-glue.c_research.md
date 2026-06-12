# Research: sources/linux/arch/arm64/crypto/sm4-ce-glue.c

## Purpose
This is the primary Linux crypto glue for the arm64 SM4 Crypto Extension backend. It registers skcipher and shash algorithms, manages key setup, scatterwalk iteration, SIMD entry, and high-level mode semantics for ECB/CBC/CTR/XTS and CMAC/XCBC/CBC-MAC.

## Important APIs/Data Structures
- `struct sm4_xts_ctx` holds two SM4 key schedules for data and tweak keys.
- `struct sm4_mac_tfm_ctx` stores an SM4 key plus mode-specific constants, and `struct sm4_mac_desc_ctx` stores the running digest block.
- Exported assembly hooks include `sm4_ce_expand_key`, `sm4_ce_crypt_block`, `sm4_ce_crypt`, `sm4_ce_cbc_enc`, `sm4_ce_cbc_dec`, `sm4_ce_cbc_cts_enc`, `sm4_ce_cbc_cts_dec`, `sm4_ce_ctr_enc`, `sm4_ce_xts_enc`, `sm4_ce_xts_dec`, and `sm4_ce_mac_update`.
- Key software entry points are `sm4_setkey`, `sm4_xts_setkey`, `sm4_ecb_do_crypt`, `sm4_cbc_crypt`, `sm4_cbc_cts_crypt`, `sm4_ctr_crypt`, `sm4_xts_crypt`, `sm4_cmac_setkey`, `sm4_xcbc_setkey`, `sm4_mac_update`, `sm4_cmac_finup`, and `sm4_cbcmac_finup`.

## Control Flow
- Key setup expands SM4 round keys in SIMD context; XTS setup verifies the combined key and expands both halves.
- ECB/CBC/CTR request handlers walk the source and destination scatterlists, handing full blocks to the assembly backend and handling any allowed tail semantics in C.
- CBC-CTS and XTS split requests into a whole-block prefix plus a special final region so ciphertext stealing is contained to one walk step.
- CMAC setup encrypts the zero block and derives subkeys by GF doubling; XCBC setup encrypts the fixed constant blocks and replaces the working key schedule with the derived key.
- `sm4_mac_update` only processes full blocks and returns the leftover byte count to the generic shash framework, which then calls the appropriate `finup`.
- Module init registers both skcipher and shash families; failure in the second registration unwinds the first.

## Dependencies
- Uses arm64 SIMD helpers, scatterwalk utilities, generic crypto helpers such as `xts_verify_key`, `crypto_inc`, and `crypto_xor_cpy`, and SM4 constants from `crypto/sm4.h`.
- Relies on assembly backends from `sm4-ce-core.S`.

## Integration Points
- Registers multiple algorithms: `ecb(sm4)`, `cbc(sm4)`, `ctr(sm4)`, `cts(cbc(sm4))`, `xts(sm4)`, `cmac(sm4)`, `xcbc(sm4)`, and `cbcmac(sm4)`.
- Exports selected low-level helpers so other SM4 CE modules, such as CCM/GCM glue, can share the same implementation.
- Bridges the Linux skcipher/shash APIs to the architecture-specific assembly kernels.

## Risks
- This file coordinates many mode-specific invariants; the most fragile areas are ciphertext stealing, XTS tail handling, and the MAC key-derivation helpers.
- `sm4_mac_update` depends on the shash framework contract that leftover bytes are passed later to `finup`; using it outside that pattern would be unsafe.
- Because CMAC/XCBC reuse the same descriptor digest shape, a subtle mistake in const selection or `enc_before`/`enc_after` flags would yield valid-looking but incorrect tags.

## Test/Build Signals
- `module_cpu_feature_match(SM4, sm4_init)` gates the whole module on hardware support.
- The algorithm arrays expose broad crypto API coverage, so kernel self-tests for skcipher and shash modes exercise most code paths.
- Successful export symbol resolution is also a build-time signal for the CCM/GCM companion modules.
