# Research: sources/linux/include/crypto/chacha.h

## Purpose
Declares ChaCha state, constants, block generation, HChaCha, stream encryption, initialization, and zeroization helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CHACHA_H`, `CHACHA_IV_SIZE`, `CHACHA_KEY_SIZE`, `CHACHA_BLOCK_SIZE`, `CHACHAPOLY_IV_SIZE`, `CHACHA_KEY_WORDS`, `CHACHA_STATE_WORDS`, `HCHACHA_OUT_WORDS`, `XCHACHA_IV_SIZE`. Important data structures/types include `chacha_state`, `chacha_constants`. Important callable APIs include `chacha_block_generic`, `chacha20_block`, `hchacha_block_generic`, `hchacha_block`, `chacha_init_consts`, `chacha_init`, `chacha_crypt`, `chacha20_crypt`, `chacha_zeroize_state`.

## Control Flow
Callers initialize constants/key/counter/nonce into `chacha_state`, generate blocks or XOR streams, and zeroize state when done. XChaCha users derive subkeys through HChaCha.

## Dependencies
Direct includes are `linux/unaligned.h`, `linux/string.h`, `linux/types.h`.

## Integration Points
ChaCha stream cipher providers, ChaCha20-Poly1305, random/crypto library users, and architecture overrides.

## Risks
Nonce size, counter position, endian loads, and state zeroization are critical. Counter wrap or IV confusion is a security bug.

## Test/Build Signals
ChaCha and HChaCha known-answer tests plus accelerated/fallback comparisons are key signals.
