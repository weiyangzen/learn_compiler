# Research: sources/linux/include/crypto/sha2.h

## Purpose
This header defines SHA-224, SHA-256, SHA-384, SHA-512, and HMAC variants with state structures, constants, optimized finup hooks, and direct helper APIs.

## Important APIs and Data Structures
Constants cover digest sizes, block sizes, initial hash values, and state sizes. Structures include block states, low-level update contexts, public hash contexts, and HMAC key/context types for SHA-224/256/384/512. APIs provide init/update/final/one-shot hashing, HMAC helpers, and `sha256_finup_2x()` with an optimization availability query.

## Control Flow
Callers initialize the chosen SHA-2 context, stream input through update helpers, and finalize output. HMAC helpers prepare ipad/opad state from keys and reuse low-level update/final logic. Optimized two-way SHA-256 finup can process two related finalizations when available.

## Dependencies
The header depends on Linux integer types and implementation files that provide compression/update/final routines.

## Integration Points
SHA-2 helpers are used by crypto algorithms, key verification, KDFs, Kerberos, and protocol code needing direct hashing without transform allocation.

## Risks
The many related context types make it easy to mix digest sizes or block sizes. HMAC raw-key and prepared-key APIs have different ownership and preprocessing expectations. Architecture optimization must match generic output exactly.

## Test and Build Signals
Signals include SHA-2 and HMAC known-answer tests for all variants, incremental boundary tests around 64- and 128-byte blocks, `sha256_finup_2x()` equivalence tests, and accelerated/generic comparison.
