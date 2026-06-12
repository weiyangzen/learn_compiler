# Research: sources/linux/lib/crypto/tests/polyval-testvecs.h

## Purpose

`polyval-testvecs.h` provides generated POLYVAL test data for the shared hash KUnit template and POLYVAL-specific all-ones stress testing. It supports deterministic verification of POLYVAL under the fixed key prepared by the KUnit driver.

## Important APIs/Data Structures

- `hash_testvecs[]` stores 25 `{ data_len, digest[POLYVAL_DIGEST_SIZE] }` entries.
- `hash_testvec_consolidated[POLYVAL_DIGEST_SIZE]` stores the expected hash-of-hashes for all message lengths 0..4096.
- `polyval_allones_hashofhashes[POLYVAL_DIGEST_SIZE]` stores the expected all-ones key/message stress result.

## Control Flow

The header has no runtime control flow. `polyval_kunit.c` includes it before the shared template, causing the template to consume `hash_testvecs` and `hash_testvec_consolidated`. The POLYVAL-specific all-ones test consumes `polyval_allones_hashofhashes`.

## Dependencies

The header assumes `size_t`, `u8`, and `POLYVAL_DIGEST_SIZE` are visible from the includer. Its contents depend on the deterministic generator noted in the file comment and the template's matching random-data algorithm.

## Integration Points

It integrates with `polyval_kunit.c` and `hash-test-template.h`. Generic symbols satisfy the template contract, while the all-ones symbol is specific to POLYVAL's KUnit suite.

## Risks

The generated values are bound to a fixed deterministic key selected by the POLYVAL KUnit driver. Any change to the deterministic input generator, key setup, or digest-size naming requires synchronized updates. The vectors alone do not test key-buffer alignment or IRQ preparation; those are handled by the driver.

## Test/Build Signals

Build success means POLYVAL constants are visible. Runtime success in the `polyval` suite means known-answer vectors, consolidated length coverage, and all-ones stress output match this header.
