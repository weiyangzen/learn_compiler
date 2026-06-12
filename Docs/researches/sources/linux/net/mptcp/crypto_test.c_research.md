# Research: sources/linux/net/mptcp/crypto_test.c

## Purpose

`crypto_test.c` provides KUnit coverage for MPTCP HMAC-SHA256 generation with fixed key/message/result vectors tailored to the MPTCP raw-key format.

## Important APIs/Data Structures

- `struct test_case` stores hex-like string literals for the two-key input, message input, and expected HMAC result.
- `tests[]` contains three deterministic test vectors.
- `mptcp_crypto_test_basic()` runs all vectors through `mptcp_crypto_hmac_sha()`.
- `mptcp_crypto_suite` registers the `mptcp-crypto` KUnit suite.

## Control Flow

The test iterates each vector, interprets the key literal as two big-endian 64-bit chunks, interprets the message literal as two big-endian 32-bit chunks, writes the message bytes with `put_unaligned_be32()`, computes the HMAC, formats all 32 output bytes as lowercase hex, and compares the string against the expected result with `KUNIT_EXPECT_STREQ()`.

## Dependencies

The file depends on KUnit, MPTCP declarations from `protocol.h`, the exported HMAC helper when tests are modular, endian helpers, and the Kconfig/Makefile KUnit object wiring.

## Integration Points

It is built as `mptcp_crypto_test.o` under `CONFIG_MPTCP_KUNIT_TEST`. It validates `crypto.c` and indirectly protects `options.c` ADD_ADDR HMAC and MP_JOIN authentication code that share the same helper.

## Risks

The test vectors are MPTCP-specific and intentionally do not reuse generic RFC HMAC vectors, so they catch regressions in this helper's endian/key layout rather than the crypto library itself. The string literals are treated as raw bytes, not decoded hex, which is easy to misread when updating tests.

## Test/Build Signals

Build with `CONFIG_KUNIT` and `CONFIG_MPTCP_KUNIT_TEST`. Expected signal is the `mptcp-crypto` KUnit suite passing all three vectors with no mismatched HMAC strings.
