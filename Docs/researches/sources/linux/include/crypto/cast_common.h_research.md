# Research: sources/linux/include/crypto/cast_common.h

## Purpose
Exports the shared CAST S-box tables used by CAST-family implementations.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CAST_COMMON_H`.

## Control Flow
There is no active flow; CAST5/CAST6 code indexes the four constant tables during round functions.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
CAST block cipher implementations.

## Risks
The arrays are algorithm constants. Any value or declaration mismatch breaks every CAST result.

## Test/Build Signals
Known-answer tests for CAST5 and CAST6 cover this contract.
