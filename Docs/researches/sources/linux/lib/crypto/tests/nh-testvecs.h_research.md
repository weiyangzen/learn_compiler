# Research: sources/linux/lib/crypto/tests/nh-testvecs.h

## Purpose

`nh-testvecs.h` provides generated known-answer data for the NH hash test. It embeds one key, one message buffer, and expected NH outputs for four message lengths.

## Important APIs/Data Structures

- `nh_test_key[NH_KEY_BYTES]` is the generated raw key byte string.
- `nh_test_msg[NH_MESSAGE_BYTES]` is the generated message byte string.
- `nh_test_val16[NH_HASH_BYTES]`, `nh_test_val96[NH_HASH_BYTES]`, `nh_test_val256[NH_HASH_BYTES]`, and `nh_test_val1024[NH_HASH_BYTES]` are expected hashes for 16, 96, 256, and 1024 bytes.

## Control Flow

The header has no executable flow. `nh_kunit.c` includes it, converts the key from little-endian byte order into CPU-endian 32-bit words, then calls `nh()` at the four covered lengths and compares against these expected outputs.

## Dependencies

The header assumes `u8`, `NH_KEY_BYTES`, `NH_MESSAGE_BYTES`, and `NH_HASH_BYTES` are available. Its file comment records generation by `./scripts/crypto/gen-hash-testvecs.py nh`.

## Integration Points

It integrates directly with `nh_kunit.c` and the `<crypto/nh.h>` constants. Unlike the generic hash-vector headers, it uses NH-specific symbol names because the NH KUnit test is handwritten and not based on `hash-test-template.h`.

## Risks

The key must be interpreted as little-endian 32-bit words by the test driver before calling `nh()`. If key conversion is skipped or duplicated, vector comparisons will fail. Coverage is limited to four message lengths against a single key/message pair.

## Test/Build Signals

Build success means NH constants are visible. Runtime success in the `nh` KUnit suite means the converted key and embedded message produce all four expected outputs.
