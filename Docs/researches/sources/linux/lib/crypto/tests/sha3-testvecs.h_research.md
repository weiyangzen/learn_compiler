# Research: sources/linux/lib/crypto/tests/sha3-testvecs.h

## Purpose
This generated header provides SHA3-256 and SHAKE consolidated test vectors for the SHA-3 KUnit suite. It is produced by `./scripts/crypto/gen-hash-testvecs.py sha3` and is included by `sha3_kunit.c`.

## Important APIs/Data Structures
`hash_testvecs[]` contains `{ data_len, digest }` entries for SHA3-256 using `SHA3_256_DIGEST_SIZE`. The selected lengths cover empty input, byte-scale messages, rate/block-adjacent sizes, multi-block sizes, page-scale sizes, and 16 KiB. `hash_testvec_consolidated` summarizes the SHA3-256 sweep. `shake128_testvec_consolidated` and `shake256_testvec_consolidated` are SHA3-256 digests of concatenated SHAKE outputs from the variable-length SHAKE tests.

## Control Flow
This header has no executable flow. The including KUnit file and hash template iterate over its data. For SHAKE, the consolidated constants are used after the test code generates many output lengths and hashes those outputs together.

## Dependencies
The header expects the including file to provide `size_t`, `u8`, `SHA3_256_DIGEST_SIZE`, and the shared template's symbol conventions. It is tightly coupled to the algorithm choices in `sha3_kunit.c`, where `HASH` is set to `sha3_256`.

## Integration Points
The file integrates with both `HASH_KUNIT_CASES` from `hash-test-template.h` and the explicit SHAKE tests in `sha3_kunit.c`. The SHAKE consolidated constants are not generic hash-template inputs; they are consumed by local SHAKE-specific test functions.

## Risks
The main risk is generator drift: if the deterministic message construction in the template changes, these consolidated outputs must be regenerated. SHAKE coverage is compacted into consolidated hashes, so a failure points to a range of generated outputs rather than one named vector unless additional diagnostics are added.

## Test/Build Signals
Compilation validates array sizes and symbol availability. Runtime failures in the `sha3` suite can identify SHA3-256 vector mismatch or SHAKE128/SHAKE256 consolidated-output mismatch.
