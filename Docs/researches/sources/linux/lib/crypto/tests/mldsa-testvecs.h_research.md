# Research: sources/linux/lib/crypto/tests/mldsa-testvecs.h

## Purpose

`mldsa-testvecs.h` embeds ML-DSA verification vectors extracted from leancrypto. It supplies one complete valid signature, message, and public-key tuple for each supported ML-DSA parameter set tested by `mldsa_kunit.c`.

## Important APIs/Data Structures

- `struct mldsa_testvector` stores `enum mldsa_alg alg`, signature length, message length, public-key length, and pointers to signature, message, and public-key byte arrays.
- `mldsa44_testvector` covers `MLDSA44`.
- `mldsa65_testvector` covers `MLDSA65`.
- `mldsa87_testvector` covers `MLDSA87`.
- Each vector uses compound literal byte arrays sized with the corresponding `MLDSA*_SIGNATURE_SIZE` and `MLDSA*_PUBLIC_KEY_SIZE` constants.

## Control Flow

The header has no runtime control flow. It is included by `mldsa_kunit.c`, which passes each vector into common validation, malformed-input, mutation, and benchmark helpers.

## Dependencies

The header assumes `enum mldsa_alg`, `MLDSA44`, `MLDSA65`, `MLDSA87`, signature-size constants, public-key-size constants, `u8`, and normal C aggregate initialization are available from the including ML-DSA test file and crypto header.

## Integration Points

The vectors integrate directly with `mldsa_verify()` calls in `mldsa_kunit.c`. Their internal layout is also used by mutation tests that modify the signature's `ctilde`, `z`, and hint-vector regions according to ML-DSA parameter metadata.

## Risks

These are large static vectors, so accidental byte edits can turn expected-valid signatures into malformed inputs and obscure failures. The KUnit driver assumes each valid signature has enough hint-vector structure for its negative tests, such as at least two nonzero hints in the first element and fewer than `omega` total hints. Length fields must remain synchronized with the pointed-to byte arrays.

## Test/Build Signals

Build success means the ML-DSA constants and enum values are visible before inclusion. Runtime success in the `mldsa` KUnit suite confirms all three vectors verify, length checks match parameter metadata, and the mutation tests can use each vector's internal structure as expected.
