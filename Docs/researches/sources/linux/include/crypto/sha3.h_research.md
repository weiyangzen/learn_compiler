# Research: sources/linux/include/crypto/sha3.h

## Purpose
This header defines SHA-3 and SHAKE constants, sponge state structures, initialization/update/final/squeeze helpers, and one-shot APIs.

## Important APIs and Data Structures
Constants define SHA3-224/256/384/512 digest, rate/block, export, and state sizes plus SHAKE default sizes. `struct sha3_state`, `struct __sha3_ctx`, `struct sha3_ctx`, and `struct shake_ctx` hold sponge state, rate, padding byte, and buffered count. APIs initialize fixed-output SHA-3 or extendable-output SHAKE contexts, update input, finalize or squeeze output, and one-shot hash/XOF data.

## Control Flow
SHA-3 callers initialize the selected rate and padding, absorb input with update, and call final for fixed-length digest. SHAKE callers initialize, absorb input, and squeeze arbitrary output length.

## Dependencies
The header depends on Linux integer and string helpers.

## Integration Points
Post-quantum algorithms, signatures, hashes, and KDF-like code can use SHA-3/SHAKE direct helpers. It also supports crypto transform implementations that need shared state definitions.

## Risks
SHA-3 and SHAKE use different domain-separation padding; mixing contexts or final/squeeze APIs will produce invalid results. Zeroization helpers must be used for contexts that hold sensitive absorbed material.

## Test and Build Signals
Signals include SHA-3 and SHAKE known-answer tests, variable-output SHAKE tests, update chunking equivalence, and state zeroization coverage where applicable.
