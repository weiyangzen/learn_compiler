# Research: sources/linux/include/crypto/hmac.h

## Purpose
Defines HMAC inner and outer pad byte constants.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_HMAC_H`, `HMAC_IPAD_VALUE`, `HMAC_OPAD_VALUE`.

## Control Flow
No runtime flow exists here; HMAC implementations XOR key blocks with the ipad/opad constants.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
HMAC template and keyed-hash implementations.

## Risks
Incorrect pad constants invalidate every HMAC digest.

## Test/Build Signals
HMAC known-answer tests validate this header.
