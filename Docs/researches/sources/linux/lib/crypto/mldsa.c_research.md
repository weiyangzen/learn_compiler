# Research: sources/linux/lib/crypto/mldsa.c

## Purpose

`mldsa.c` implements ML-DSA signature verification for the kernel crypto library, including parameter handling, decoding, NTT arithmetic, challenge sampling, hint application, and FIPS self-test setup.

## Important APIs and Data Structures

- `enum mldsa_alg` selects a parameter set; this file defines parameter metadata in `struct mldsa_parameter_set`.
- `struct mldsa_ring_elem` stores one 256-coefficient polynomial over `Z_q`.
- `struct mldsa_verification_workspace` aggregates decoded public-key/signature material and scratch polynomials.
- Core helpers include `Zq_mult()`, `ntt()`, `invntt_and_mul_2_32()`, `decode_t1_elem()`, `decode_z()`, `decode_hint_vector()`, `sample_in_ball()`, `rej_ntt_poly()`, `use_hint()`, and `encode_w1()`.
- `mldsa_verify()` is the exported verification API.

## Control Flow

Verification selects parameters, validates public-key and signature lengths, decodes `rho`, `t1`, challenge seed, `z`, and hint vector, and rejects malformed encodings. It samples the sparse challenge polynomial, transforms data with NTT operations, reconstructs the verifier-side `w1` value using public key, signature `z`, challenge, and hints, encodes `w1`, hashes the message/public context according to the ML-DSA transcript, and compares the recomputed challenge with the signature challenge. Module initialization can run a FIPS known-answer verification using vectors from the FIPS headers.

## Dependencies

The file depends on ML-DSA public headers, SHAKE/SHA3 or XOF helpers used for sampling and hashing, kernel allocation/initialization annotations, constant-time comparison utilities, KUnit export helpers for selected internals, and FIPS test data headers.

## Integration Points

`mldsa_verify()` is exported for kernel users needing post-quantum signature verification. `fips-mldsa.h` provides self-test vectors. `sources/linux/lib/crypto/tests/mldsa_kunit.c` exercises verification and selected helper behavior.

## Risks

ML-DSA verification is encoding- and bounds-sensitive: accepting noncanonical `z`, malformed hints, or wrong parameter lengths can break security. NTT arithmetic depends on exact modulus constants and zeta tables. Transcript construction and domain separation must match the standard and test vectors. Workspace size and stack/heap placement are important because polynomials are large.

## Test and Build Signals

Build signals include successful module init with FIPS test code when enabled and exported `mldsa_verify`. Runtime signals include ML-DSA KUnit vectors, FIPS ML-DSA-65 self-test passing, malformed signature rejection, boundary checks for `omega`/hint decoding, and helper tests for `use_hint`.
