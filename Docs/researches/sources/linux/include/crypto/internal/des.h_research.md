# Research: sources/linux/include/crypto/internal/des.h

## Purpose
This header centralizes DES and 3DES key verification helpers for crypto transforms, skciphers, and AEAD wrappers, including FIPS weak-key rejection behavior.

## Important APIs and Data Structures
The important helpers are `crypto_des_verify_key()`, `des3_ede_verify_key()`, `crypto_des3_ede_verify_key()`, `verify_skcipher_des_key()`, `verify_skcipher_des3_key()`, `verify_aead_des_key()`, and `verify_aead_des3_key()`.

## Control Flow
DES helpers validate key length, check weak keys when FIPS rules require it, and set `CRYPTO_TFM_RES_WEAK_KEY` on the relevant transform when weak material is rejected. Skcipher and AEAD wrappers convert their transform to the common crypto tfm before applying the same validation logic.

## Dependencies
The header depends on `linux/crypto.h`, `linux/fips.h`, public DES constants/helpers, AEAD, and skcipher APIs.

## Integration Points
DES, 3DES, and mode drivers call these helpers from their setkey paths. The helpers align low-level cipher behavior with skcipher and AEAD wrappers so weak-key handling is consistent.

## Risks
FIPS behavior changes whether weak keys are accepted or rejected, so callers must propagate return codes and transform flags. 3DES keying options require exact key length handling; accepting partial or degenerate keys would weaken security.

## Test and Build Signals
Signals include DES/3DES known-answer tests, weak-key tests under FIPS and non-FIPS configurations, setkey error propagation through skcipher and AEAD transforms, and builds with DES algorithms enabled.
