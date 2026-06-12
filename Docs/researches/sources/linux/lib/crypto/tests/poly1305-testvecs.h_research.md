# Research: sources/linux/lib/crypto/tests/poly1305-testvecs.h

## Purpose

`poly1305-testvecs.h` contains generated Poly1305 expected values for the shared hash-template tests plus a dedicated all-ones stress result. It supports the Poly1305 KUnit suite's deterministic known-answer and edge-case checks.

## Important APIs/Data Structures

- `hash_testvecs[]` stores 25 `{ data_len, digest[POLY1305_DIGEST_SIZE] }` entries.
- `hash_testvec_consolidated[POLY1305_DIGEST_SIZE]` stores the expected digest/MAC consolidation for lengths 0..4096 under the fixed test key.
- `poly1305_allones_macofmacs[POLY1305_DIGEST_SIZE]` stores the expected final MAC for the long-running all-ones key/message stress test.

## Control Flow

The header has no executable flow. `poly1305_kunit.c` initializes a deterministic fixed key, uses the shared template to process `hash_testvecs` and `hash_testvec_consolidated`, and uses `poly1305_allones_macofmacs` in its cumulative all-ones edge-case test.

## Dependencies

The header assumes `size_t`, `u8`, and `POLY1305_DIGEST_SIZE` are visible. It depends on the generator and test template using the same deterministic input generation, as recorded by the file comment.

## Integration Points

It integrates with `poly1305_kunit.c` and `hash-test-template.h`. The generic vector symbols match the shared template's expected names, while `poly1305_allones_macofmacs` is specific to the Poly1305 KUnit driver.

## Risks

The vectors are meaningful only with the deterministic fixed key chosen by the KUnit driver. Poly1305 key clamping and modular-reduction bugs may not be fully exposed by the generic vectors, which is why the file also carries the all-ones stress expected value. Any generator change requires regenerating this header.

## Test/Build Signals

Build success means Poly1305 digest constants are visible. Runtime success in the `poly1305` KUnit suite includes vector matches, consolidated length coverage, and the all-ones MAC-of-MACs check matching this header.
