# Research: sources/linux/lib/crypto/tests/md5-testvecs.h

## Purpose

`md5-testvecs.h` provides generated MD5 and HMAC-MD5 expected values for the shared hash KUnit template. It lets `md5_kunit.c` validate deterministic message-length vectors, exhaustive short-length consolidation, and HMAC consolidation.

## Important APIs/Data Structures

- `hash_testvecs[]` stores 25 `{ data_len, digest[MD5_DIGEST_SIZE] }` entries.
- `hash_testvec_consolidated[MD5_DIGEST_SIZE]` stores the expected digest of all MD5 digests for lengths 0..4096.
- `hmac_testvec_consolidated[MD5_DIGEST_SIZE]` stores the expected HMAC-MD5 consolidation value across the template's message/key-length matrix.

## Control Flow

The header has no executable flow. When included by `md5_kunit.c`, the shared template uses `hash_testvecs` for known-answer checks, `hash_testvec_consolidated` for all-length coverage, and `hmac_testvec_consolidated` inside the optional HMAC case.

## Dependencies

The header assumes `size_t`, `u8`, and `MD5_DIGEST_SIZE` are visible. Its file comment records generation by `./scripts/crypto/gen-hash-testvecs.py md5`, so the data depends on that generator and the template's deterministic random algorithm.

## Integration Points

It integrates only through `md5_kunit.c` and `hash-test-template.h`. The generic symbol names are part of the template contract and are intentionally not MD5-prefixed.

## Risks

MD5 is legacy and collision-prone, but these tests validate implementation behavior, not suitability for new cryptographic designs. If the generator or deterministic random sequence changes, this header and the template must change together. HMAC vectors rely on the concrete HMAC-MD5 API exported by the included crypto header.

## Test/Build Signals

Build success means the MD5 constants are visible before inclusion. Runtime success appears in the `md5` KUnit suite when MD5 vectors, the all-length consolidated digest, and the HMAC-MD5 consolidated digest match.
