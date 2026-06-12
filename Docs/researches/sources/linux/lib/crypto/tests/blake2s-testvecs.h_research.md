# Research: sources/linux/lib/crypto/tests/blake2s-testvecs.h

## Purpose
This header provides BLAKE2s test vectors for the generic hash test template and BLAKE2s-specific keyed/output-length coverage.

## Important APIs/Data Structures
It defines `hash_testvecs[]`, `hash_testvec_consolidated[BLAKE2S_HASH_SIZE]`, and `blake2s_keyed_testvec_consolidated[BLAKE2S_HASH_SIZE]`.

## Control Flow
There is no executable control flow.  The BLAKE2s KUnit suite includes this header, then template-generated tests and BLAKE2s-specific aggregate checks consume the data.

## Dependencies
It depends on BLAKE2s digest-size constants and `hash-test-template.h` vector structure conventions.  It is included by `blake2s_kunit.c`.

## Integration Points
The vectors support the `blake2s` KUnit suite selected by `CRYPTO_LIB_BLAKE2S_KUNIT_TEST`.  Because BLAKE2s is always built for `/dev/random`, the Kconfig dependency is lighter than most crypto tests.

## Risks
Expected consolidated values are coupled to deterministic random generation and the exact key/output-length test loop.  Vector drift requires synchronized updates to the C tests and expected constants.

## Test/Build Signals
Successful KUnit compilation checks structure compatibility.  Passing `blake2s` KUnit tests validate the vectors and aggregate keyed/output-length coverage.
