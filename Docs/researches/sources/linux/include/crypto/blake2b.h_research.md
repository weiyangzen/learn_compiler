# Research: sources/linux/include/crypto/blake2b.h

## Purpose
Declares BLAKE2b constants, context, initialization helpers, update/final functions, and one-shot hashing helper.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_BLAKE2B_H`. Important data structures/types include `blake2b_lengths`, `blake2b_ctx`, `blake2b_iv`. Important callable APIs include `__blake2b_init`, `blake2b_init`, `blake2b_init_key`, `blake2b_update`, `blake2b_final`, `blake2b`.

## Control Flow
Users initialize the context with output length and optional key, feed data through `blake2b_update()`, and finish with `blake2b_final()`. The one-shot helper wraps the same sequence.

## Dependencies
Direct includes are `linux/bug.h`, `linux/types.h`, `linux/string.h`.

## Integration Points
Kernel crypto library users and hash algorithm registrations for BLAKE2b.

## Risks
Output length, keyed initialization, finalization flag handling, and partial block accounting are correctness-sensitive.

## Test/Build Signals
BLAKE2b known-answer tests for keyed and unkeyed modes validate the API.
