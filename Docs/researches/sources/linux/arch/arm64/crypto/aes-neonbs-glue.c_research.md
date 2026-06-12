# Research: sources/linux/arch/arm64/crypto/aes-neonbs-glue.c

## Purpose
This file exposes the arm64 bit-sliced AES assembly implementation as Linux `skcipher` algorithms. It owns key setup, scatterwalk traversal, SIMD state management, mode-specific fallback behavior, and algorithm registration.

## Important APIs/Data Structures
- `struct aesbs_ctx` stores the converted bit-sliced round keys plus the AES round count.
- `struct aesbs_cbc_ctr_ctx` extends the base context with a conventional encryption key schedule for fallback NEON CBC/CTR helpers.
- `struct aesbs_xts_ctx` stores the main bit-sliced key, tweak key schedule, and a conventional AES context for ciphertext stealing helpers.
- Key setup functions are `aesbs_setkey`, `aesbs_cbc_ctr_setkey`, and `aesbs_xts_setkey`.
- Main request handlers are `ecb_encrypt`, `ecb_decrypt`, `cbc_encrypt`, `cbc_decrypt`, `ctr_encrypt`, `xts_encrypt`, and `xts_decrypt`.

## Control Flow
- `aesbs_setkey` expands the caller key with `aes_expandkey`, computes the AES round count, and converts round keys into the bit-sliced layout.
- `__ecb_crypt` walks the request and dispatches whole-block ranges to either `aesbs_ecb_encrypt` or `aesbs_ecb_decrypt`.
- CBC encryption intentionally falls back to `neon_aes_cbc_encrypt`, while CBC decryption uses the bit-sliced assembly helper.
- CTR encryption uses the bit-sliced helper for full eight-block groups, then falls back to `neon_aes_ctr_encrypt` for the final partial group or sub-block tail.
- `__xts_crypt` handles the complicated XTS split: full eight-block groups use the bit-sliced helper, while the last partial region and ciphertext stealing are delegated to the conventional NEON XTS routines.
- `aes_init` registers four algorithms after checking `cpu_have_named_feature(ASIMD)`.

## Dependencies
- Uses arm64 SIMD helpers from `asm/neon.h`, `asm/simd.h`, and `crypto/internal/simd.h`.
- Consumes the assembly entry points from `aes-neonbs-core.S`.
- Depends on generic kernel crypto helpers such as `skcipher_walk`, `scatterwalk_ffwd`, `xts_verify_key`, and the generic AES key expander.

## Integration Points
- Registers `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, and `xts(aes)` with driver names ending in `-neonbs`.
- Integrates with the Linux crypto API's walk-based streaming interface, so it can process scattered or in-place buffers.
- Cooperates with other arm64 AES implementations by explicitly reusing standard NEON helpers where the bit-sliced backend is not ideal.

## Risks
- Context layout must stay synchronized with assembly expectations, especially round counts and bit-sliced key alignment.
- The split between bit-sliced and non-bit-sliced helpers makes tail behavior subtle; regressions are most likely in last-walk and ciphertext-stealing logic.
- CTR tail handling temporarily repacks short input into a local buffer, so overlap and copy direction must remain correct.
- XTS requires exact one-time tweak-key initialization semantics; passing `first` incorrectly would desynchronize tweak advancement.

## Test/Build Signals
- `MODULE_ALIAS_CRYPTO` entries advertise four AES modes and make this implementation eligible for crypto self-tests.
- The module will fail initialization with `-ENODEV` on hardware lacking `ASIMD`.
- Build-time validation comes from direct assembler symbol references and static algorithm table wiring; runtime validation comes from standard skcipher algorithm tests.
