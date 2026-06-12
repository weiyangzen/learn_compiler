# Research: sources/linux/lib/tests/checksum_kunit.c

## Purpose
This KUnit suite validates checksum primitives used by IP networking: `csum_partial()`, `csum_fold()`, `ip_fast_csum()`, and `csum_ipv6_magic()`. It compares deterministic buffers and seed sums against precomputed expected results across lengths, alignments, carries, and pseudo-header inputs.

## Important APIs/data structures
The file defines large fixture arrays: `random_buf`, `expected_results`, `init_sums_no_overflow`, `expected_csum_ipv6_magic`, and `expected_fast_csum`. Helper conversion functions `to_sum16()` and `to_wsum()` wrap raw integers as checksum types. `full_csum(buff, len, sum)` combines `csum_partial()` with `csum_fold()`, and `CHECK_EQ` compares forced integer representations.

## Control flow
`assert_setup_correct()` validates fixture lengths and assumptions. `test_csum_fixed_random_inputs()` runs checksums over random fixture bytes with varying lengths and alignment. `test_csum_all_carry_inputs()` and `test_csum_no_carry_inputs()` exercise carry behavior using crafted initial sums. `test_ip_fast_csum()` validates IPv4 header checksum sizes from `IPv4_MIN_WORDS` to `IPv4_MAX_WORDS`. `test_csum_ipv6_magic()` validates IPv6 pseudo-header checksum results over `NUM_IPv6_TESTS` cases.

## Dependencies
The suite includes `<kunit/test.h>`, `<asm/checksum.h>`, and `<net/ip6_checksum.h>`. It depends on architecture checksum implementations matching generic checksum semantics and on endian-aware expected fixture handling described in comments.

## Integration points
The suite name is `"checksum"` and registration uses `kunit_test_suites(&checksum_test_suite)`. The Makefile builds it via `obj-$(CONFIG_CHECKSUM_KUNIT) += checksum_kunit.o`.

## Risks
The expected arrays are dense and easy to corrupt during maintenance. Architecture-specific checksum implementations may expose endian or alignment regressions, which is intended but can make failures platform-specific. The fixture comments note little-endian values with big-endian byte swapping expectations.

## Test/build signals
Passing means all deterministic checksum outputs match the fixture tables for partial/folded checksums, IPv4 fast checksums, and IPv6 pseudo-header checksums. Build success requires `CONFIG_CHECKSUM_KUNIT` and the relevant networking checksum headers.
