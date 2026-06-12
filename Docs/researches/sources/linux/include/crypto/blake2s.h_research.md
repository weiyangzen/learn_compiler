# Research: sources/linux/include/crypto/blake2s.h

## Purpose
Declares BLAKE2s constants, context, initialization helpers, update/final functions, and one-shot hashing helper.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_BLAKE2S_H`. Important data structures/types include `blake2s_lengths`, `blake2s_ctx`, `blake2s_iv`. Important callable APIs include `__blake2s_init`, `blake2s_init`, `blake2s_init_key`, `blake2s_update`, `blake2s_final`, `blake2s`.

## Control Flow
Users initialize the context with output length and optional key, stream input with update, then finalize. The helper performs the complete sequence for one buffer.

## Dependencies
Direct includes are `linux/bug.h`, `linux/kconfig.h`, `linux/types.h`, `linux/string.h`.

## Integration Points
WireGuard-style library users, hash providers, and crypto selftest code.

## Risks
Keyed mode preloads a block into the state; incorrect length checks or finalization can produce digest mismatches.

## Test/Build Signals
BLAKE2s known-answer tests and architecture fallback builds are key signals.
