# Research: sources/linux/lib/crypto/tests/mldsa_kunit.c

## Purpose

`mldsa_kunit.c` provides KUnit tests and optional benchmarks for ML-DSA signature verification. It validates successful verification for ML-DSA-44, ML-DSA-65, and ML-DSA-87 vectors, checks malformed signature and public-key handling, mutates valid inputs, verifies hint processing against a reference translation of FIPS 204 pseudocode, and times verification when benchmarking is enabled.

## Important APIs/Data Structures

- `params[]` stores per-parameter-set signature length, public-key length, `k`, `lambda`, `gamma1`, `beta`, and `omega`.
- `struct mldsa_testvector` and the three concrete vectors come from `mldsa-testvecs.h`.
- `do_mldsa_and_assert_success()` wraps `mldsa_verify()` for valid signatures.
- `test_mldsa_z_range()` mutates the encoded `z` vector and checks `-EBADMSG` versus `-EKEYREJECTED`.
- `test_mldsa_bad_hints()` corrupts encoded hint vectors and expects `-EBADMSG`.
- `test_mldsa_mutation()` flips random bits in signatures, messages, and public keys.
- `decompose_ref()` and `use_hint_ref()` are mechanical reference helpers for `mldsa_use_hint()`.

## Control Flow

Each per-algorithm KUnit case calls `test_mldsa()` with its vector. That helper verifies declared lengths, confirms the valid signature, checks too-short and too-long signature/public-key inputs, checks a shortened message rejection, then runs `z`-range, hint-vector, and random mutation subtests. The `z` test rewrites the first coefficient to out-of-range and in-range values and expects malformed-signature versus genuine signature-failure errors. The hint test manipulates cumulative counts, ordering, and extra indices. The `mldsa_use_hint` test exhaustively compares all relevant `h` and `r` values for both supported `gamma2` choices against the reference implementation. Benchmarks warm up and then time 200 verification operations.

## Dependencies

The file depends on `<crypto/mldsa.h>`, KUnit, `<linux/random.h>`, `<linux/unaligned.h>`, and `mldsa-testvecs.h`. It uses exported-for-KUnit `mldsa_use_hint()` via `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`, kernel error codes, random bit-position selection, and timekeeping helpers for benchmarks.

## Integration Points

The suite registers as `mldsa` and directly exercises the ML-DSA verification API. Its negative tests depend on the signature encoding layout `ctilde || z || h`, parameter constants from the crypto API, and FIPS 204 decomposition/use-hint semantics.

## Risks

This file intentionally depends on signature internals, so encoding-layout changes require synchronized test updates. Random mutation loops give broad confidence but are not exhaustive. The exhaustive `mldsa_use_hint` loop scans every `r` from 0 to `Q - 1` for two parameter choices, which is strong but potentially expensive for KUnit runs. Error-code distinctions are part of the tested contract and should not be changed casually.

## Test/Build Signals

Build success requires ML-DSA verification APIs, size constants, and the exported testing namespace. Runtime success means valid vectors verify, malformed lengths and malformed encoded components return expected errors, random bit flips invalidate signatures, `mldsa_use_hint()` matches the reference for all tested inputs, and benchmark cases skip unless `CONFIG_CRYPTO_LIB_BENCHMARK` is enabled.
