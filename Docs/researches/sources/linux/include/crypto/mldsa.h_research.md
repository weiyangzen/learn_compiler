# Research: sources/linux/include/crypto/mldsa.h

## Purpose
This header exposes ML-DSA algorithm identifiers, key/signature size constants, and verification helpers for post-quantum signature support.

## Important APIs and Data Structures
`enum mldsa_alg` identifies ML-DSA parameter sets. Constants define public-key and signature sizes for MLDSA44, MLDSA65, and MLDSA87. `mldsa_verify()` verifies a signature against a message and public key; `mldsa_use_hint()` supports ML-DSA rounding/hint arithmetic.

## Control Flow
Callers select the parameter set, validate public key and signature lengths against the constants, and call `mldsa_verify()` with message bytes. The verifier uses hint arithmetic as part of reconstructing and checking the signature relation.

## Dependencies
The header depends on Linux integer types and implementation files that provide the ML-DSA math.

## Integration Points
The public-key/signature subsystem can use this header for ML-DSA verification. It is a bridge between encoded key/signature parsing and algorithm implementation.

## Risks
ML-DSA parameter-set confusion, length mismatch, and hint arithmetic bugs can cause false accepts or rejects. Post-quantum code also tends to be sensitive to constant-time behavior and strict input validation.

## Test and Build Signals
Signals include ML-DSA known-answer verification tests for all parameter sets, malformed signature rejection, public-key length checks, and builds with ML-DSA support enabled.
