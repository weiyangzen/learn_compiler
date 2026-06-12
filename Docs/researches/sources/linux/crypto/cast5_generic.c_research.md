# Research: sources/linux/crypto/cast5_generic.c

## Purpose
Provides the generic CAST-128/CAST5 software cipher, including the RFC2144 key schedule, 12-vs-16-round selection for short keys, and Crypto API registration.

## Important APIs/Data Structures
- Static S-box tables `s5`, `s6`, `s7`, `sb8` plus shared `cast_s1..cast_s4`.
- `__cast5_encrypt()`, `__cast5_decrypt()`: exported core block functions.
- `key_schedule()` and `cast5_setkey()`.
- `struct cast5_ctx`: stores mask/rotation subkeys and reduced-round flag `rr`.

## Control Flow
`cast5_setkey()` zero-pads the input key to 16 bytes, marks `rr = 1` when the key is 80 bits or less, translates the padded key into four 32-bit words, and runs `key_schedule()` twice: once to derive masking subkeys `Km[]`, once to derive rotation subkeys `Kr[]` masked to 5 bits.

Encryption/decryption split the 64-bit block into left/right halves and execute the CAST round pattern with alternating `F1/F2/F3` functions. When `rr` is set, the last four rounds are omitted, matching the reduced-round CAST5 specification for short keys. The registered wrapper simply forwards tfm context and buffers to the exported core routines.

## Dependencies
- Shared CAST tables from `cast_common.c`.
- Crypto API cipher registration and unaligned access helpers.

## Integration Points
- Exports core encrypt/decrypt/setkey helpers for reuse.
- Registered as `cast5` / `cast5-generic` for mode templates and direct users.

## Risks
- The reduced-round behavior for short keys is spec-correct but easy to miss when reviewing security properties.
- Key schedule logic is dense and macro-driven; refactors are high risk.

## Test/Build Signals
- Module init registers one block cipher algorithm.
- No dedicated self-test logic is embedded here.
