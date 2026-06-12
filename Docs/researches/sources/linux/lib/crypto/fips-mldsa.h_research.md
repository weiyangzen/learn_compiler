# Research: sources/linux/lib/crypto/fips-mldsa.h

## Purpose

`fips-mldsa.h` supplies ML-DSA known-answer material used for FIPS power-on self-tests of the ML-DSA verification implementation.

## Important APIs and Data Structures

- `fips_test_mldsa65_signature[]` is a static ML-DSA-65 signature test vector.
- `fips_test_mldsa65_public_key[]` is the matching public key.
- `fips_test_mldsa65_message[]` is the message authenticated by the signature.
- All arrays are `__initconst` and `__maybe_unused`, so they are intended for initialization-time self-test code and can be discarded afterward.

## Control Flow

This header has no executable control flow. A consumer includes it, passes the arrays to ML-DSA verification during initialization, and treats successful verification as the self-test signal.

## Dependencies

The header depends on kernel type definitions for `u8` and on init-section annotations being available through the including C file. The vector format is tied to the ML-DSA-65 parameter set implemented in `mldsa.c`.

## Integration Points

It is paired with `mldsa.c` and generic FIPS self-test infrastructure. The data should be included only by code that performs the ML-DSA self-test, not by normal runtime callers.

## Risks

Any byte change invalidates the self-test and may cause the implementation to fail initialization in FIPS contexts. Because the arrays are large and static, accidental inclusion from multiple translation units could waste init memory. The header provides data only; it does not enforce that self-tests are run.

## Test and Build Signals

Build signals include successful inclusion without duplicate symbol issues due to `static`. Runtime signals are ML-DSA-65 self-test verification passing with the signature, public key, and message from this header.
