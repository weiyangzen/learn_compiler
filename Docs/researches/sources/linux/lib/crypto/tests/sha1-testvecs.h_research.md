# Research: sources/linux/lib/crypto/tests/sha1-testvecs.h

## Purpose

`sha1-testvecs.h` provides generated SHA-1 and HMAC-SHA1 expected values for the shared hash KUnit template. It supports deterministic known-answer, exhaustive short-length consolidation, and HMAC consolidation checks.

## Important APIs/Data Structures

- `hash_testvecs[]` stores generated `{ data_len, digest[SHA1_DIGEST_SIZE] }` entries.
- `hash_testvec_consolidated[SHA1_DIGEST_SIZE]` stores the expected digest of all per-length SHA-1 digests for lengths 0..4096.
- `hmac_testvec_consolidated[SHA1_DIGEST_SIZE]` stores the expected HMAC-SHA1 consolidation result for the template's key/message-length sweep.

## Control Flow

The header has no executable flow. `sha1_kunit.c` includes it before the shared template, and the template consumes the generic vector symbols during SHA-1 and HMAC-SHA1 test cases.

## Dependencies

The header assumes `size_t`, `u8`, and `SHA1_DIGEST_SIZE` are visible. It depends on generated data from `./scripts/crypto/gen-hash-testvecs.py sha1` matching the template's deterministic data generation.

## Integration Points

It integrates with `sha1_kunit.c` and `hash-test-template.h`. Its generic symbol names are intentionally shared with other hash vector headers and are scoped by inclusion in a single test translation unit.

## Risks

SHA-1 is collision-broken, but this header tests implementation compatibility and HMAC behavior rather than recommending algorithm use. Any mismatch between generator, template, and fixed data sequence will cause consolidated checks to fail. The vectors do not by themselves test guard pages, alignment, or IRQ behavior; the shared template supplies those.

## Test/Build Signals

Build success means SHA-1 digest constants are available. Runtime success appears when the `sha1` KUnit suite passes vector, consolidated length, and HMAC consolidated checks.
