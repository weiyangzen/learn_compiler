# Research: sources/linux/include/crypto/arc4.h

## Purpose
Declares the ARC4 stream cipher context and direct setkey/crypt helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ARC4_H`, `ARC4_MIN_KEY_SIZE`, `ARC4_MAX_KEY_SIZE`, `ARC4_BLOCK_SIZE`. Important data structures/types include `arc4_ctx`. Important callable APIs include `arc4_setkey`, `arc4_crypt`.

## Control Flow
A caller initializes `arc4_ctx` with `arc4_setkey()` and then streams bytes through `arc4_crypt()`, which updates the permutation indices as it emits keystream.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
Legacy crypto users and ARC4 algorithm implementations.

## Risks
ARC4 is cryptographically obsolete; remaining use should be compatibility-only. State reuse and key length validation are correctness risks.

## Test/Build Signals
Known-answer tests and builds of legacy ARC4 users are the useful signals.
