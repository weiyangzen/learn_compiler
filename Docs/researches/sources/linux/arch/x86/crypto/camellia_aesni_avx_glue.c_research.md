# Research: sources/linux/arch/x86/crypto/camellia_aesni_avx_glue.c

## Purpose
This file is the AVX/AES-NI Camellia skcipher glue layer. It registers 16-way ECB and CBC-decrypt acceleration while falling back to 2-way and scalar Camellia helpers for smaller request tails.

## Important APIs/Data Structures
- Exported assembly hooks: `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, `camellia_cbc_dec_16way`.
- Shared helpers from lower-width code: `camellia_enc_blk_2way`, `camellia_dec_blk_2way`, `camellia_decrypt_cbc_2way`, `camellia_enc_blk`, `camellia_dec_blk`.
- Registered algorithms: `ecb(camellia)` / `ecb-camellia-aesni` and `cbc(camellia)` / `cbc-camellia-aesni`.

## Control Flow
- `camellia_setkey` delegates to the common `__camellia_setkey`.
- ECB uses 16-way processing first, then 2-way, then scalar.
- CBC encryption remains scalar, but CBC decryption uses the 16-way vector helper first, then 2-way, then scalar.
- Module init checks `AVX`, `AES`, and `OSXSAVE`, validates YMM state support, and registers the skciphers if the platform is usable.

## Dependencies
- Includes `camellia.h` and `ecb_cbc_helpers.h`.
- Relies on the generic Camellia glue for key schedule generation and lower-width fallback routines.
- Uses x86 CPU/xstate feature checks from kernel infrastructure.

## Integration Points
- Registers only skcipher algorithms; the standalone cipher API stays in `camellia_glue.c`.
- Exports the 16-way assembly symbols so higher-width code can reuse them.
- Shares the same `struct camellia_ctx` contract as the scalar and AVX2 implementations.

## Risks
- Because CBC encrypt is scalar while CBC decrypt is vectorized, maintenance changes must preserve exact mode semantics across two very different implementations.
- The file depends on lower-width helpers declared in `camellia.h`; declaration or ABI drift there would break tail handling.
- Feature checks must remain strict because the assembly routines assume YMM state is enabled, not merely available in CPUID.

## Test/Build Signals
- Driver priority `400` positions this module between the generic x86 Camellia backend and the AVX2 variant.
- Exported 16-way symbols are evidence that this file is intentionally part of a layered acceleration stack, not a terminal leaf.
