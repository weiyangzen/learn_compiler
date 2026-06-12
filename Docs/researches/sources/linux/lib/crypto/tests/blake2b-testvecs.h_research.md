# Research: sources/linux/lib/crypto/tests/blake2b-testvecs.h

## Purpose
This header provides BLAKE2b test vectors for the generic hash test template and BLAKE2b-specific keyed/output-length coverage.

## Important APIs/Data Structures
It defines `hash_testvecs[]` for unkeyed BLAKE2b with default digest length, `hash_testvec_consolidated[BLAKE2B_HASH_SIZE]`, and `blake2b_keyed_testvec_consolidated[BLAKE2B_HASH_SIZE]`.

## Control Flow
There is no executable flow in this header.  The BLAKE2b KUnit suite includes it and the hash template iterates the unkeyed vectors, while the BLAKE2b-specific tests compare aggregate keyed/output-length results against the consolidated keyed digest.

## Dependencies
It depends on BLAKE2b digest-size constants and the structure expected by `hash-test-template.h`.  It is included by `blake2b_kunit.c`.

## Integration Points
The vectors feed both reusable hash tests and BLAKE2b-specific exhaustive key-length/output-length checks.  They are part of the KUnit validation path selected by `CRYPTO_LIB_BLAKE2B_KUNIT_TEST`.

## Risks
The consolidated values are sensitive to deterministic random-data generation in the test template and BLAKE2b-specific loop order.  Any intentional change to those generators requires regenerating this header's expected digests.

## Test/Build Signals
Successful KUnit compilation confirms the vector shape.  Passing `blake2b` KUnit tests validate both static vectors and consolidated keyed coverage.
