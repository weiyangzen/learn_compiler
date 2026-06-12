# Research: sources/linux/lib/tests/base64_kunit.c

## Purpose
This KUnit suite validates Base64 encoding and decoding, including standard padded/unpadded forms, URL-safe and IMAP variants, invalid input handling, NUL-in-input rejection, and simple performance logging for representative buffer sizes.

## Important APIs/data structures
The suite uses `base64_encode()`, `base64_decode()`, and `enum base64_variant` values `BASE64_STD`, `BASE64_URLSAFE`, and `BASE64_IMAP`. Test helpers include `expect_encode_ok()`, `expect_decode_ok()`, `expect_decode_err()`, `bench_encode_ns()`, `bench_decode_ns()`, and `run_perf_and_check()`.

## Control flow
`base64_test_suite` registers four cases: `base64_performance_tests`, `base64_std_encode_tests`, `base64_std_decode_tests`, and `base64_variant_tests`. The encode/decode tests compare known RFC-style strings for empty input through common words and longer alphabet strings. Variant tests derive URL-safe and IMAP encodings from standard output by replacing alphabet characters, then decode back to the original bytes.

## Dependencies
The file includes `<kunit/test.h>` and `<linux/base64.h>`, and uses `kmalloc()`, `kfree()`, `get_random_bytes()`, `ktime_get_ns()`, and `div64_u64()` through kernel headers. It depends on the Base64 implementation accepting a padding boolean and variant enum.

## Integration points
`kunit_test_suite(base64_test_suite)` exposes the suite as `"base64"`. The Makefile builds it via `obj-$(CONFIG_BASE64_KUNIT) += base64_kunit.o`.

## Risks
The performance tests allocate buffers and log timing with `kunit_info()`, so results are environment-sensitive and should not be treated as strict benchmarks. Fixed-size stack buffers in helpers assume encoded/decoded fixtures stay under their current limits. Error expectations depend on the implementation's `-1` decode failure convention.

## Test/build signals
Passing requires exact encoded strings, successful round trips for valid cases, `-1` for malformed inputs, and matching variant transformations. Build success requires `CONFIG_BASE64_KUNIT` and the Base64 API declarations.
