# Research: sources/linux/lib/crypto/fips.h

## Purpose

`fips.h` provides small cryptographic known-answer vectors shared by FIPS self-test code for hashes, HMACs, SHA3, and AES-CMAC.

## Important APIs and Data Structures

- `fips_test_data[]` is the common test message.
- `fips_test_key[]` is the common symmetric/HMAC key input.
- Expected outputs include `fips_test_hmac_sha1_value[]`, `fips_test_hmac_sha256_value[]`, `fips_test_hmac_sha512_value[]`, `fips_test_sha3_256_value[]`, and `fips_test_aes_cmac_value[]`.
- All arrays are `static const u8` with `__initconst __maybe_unused` annotations.

## Control Flow

The header itself has no control flow. Including self-test code hashes or authenticates the shared data/key with a specific algorithm and compares the result with the corresponding expected value.

## Dependencies

The file depends on `u8` definitions and init-section annotation macros from the including environment. It assumes consumers know the correct digest/MAC sizes for each array.

## Integration Points

This header is a data source for crypto library self-tests, especially initialization-time FIPS validation paths. It complements algorithm implementations but does not include or call them directly.

## Risks

The vectors are security gate material; accidental edits can break FIPS initialization or, worse, weaken test coverage if expected outputs are mismatched to test data. Because all definitions are `static`, multiple includes are link-safe but can duplicate data in separate translation units.

## Test and Build Signals

Successful build signals are absence of duplicate symbol errors and placement in init-only sections. Runtime signals are self-test comparisons succeeding for each algorithm that consumes these vectors.
