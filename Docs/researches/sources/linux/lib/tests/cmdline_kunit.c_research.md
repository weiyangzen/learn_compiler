# Research: sources/linux/lib/tests/cmdline_kunit.c

## Purpose
This KUnit suite tests integer and range parsing helpers from `cmdline.c`, mainly edge cases for malformed separators, signs, empty strings, and range syntax.

## Important APIs/data structures
The target APIs are `get_option()` and `get_options()`. Fixtures are `cmdline_test_strings`, `cmdline_test_values`, `cmdline_test_range_strings`, and `cmdline_test_range_values`. Helpers `cmdline_do_one_test()` and `cmdline_do_one_range_test()` centralize return-code, pointer-offset, and parsed-array checks.

## Control flow
`cmdline_test_noint()` feeds strings without a leading integer and checks that only a leading `-` advances the pointer. `cmdline_test_lead_int()` prepends a random byte-sized integer to each fixture and checks parser return codes and offsets. `cmdline_test_tail_int()` appends an integer after each fixture to test trailing-number behavior. `cmdline_test_range()` validates range expansion, validation-only mode with `nints == 0`, and no out-of-bounds writes.

## Dependencies
The file includes KUnit plus kernel, random, and string helpers. It uses `get_random_u8()`, `sprintf()`, `strlen()`, `strcmp()`, `memset()`, and `memchr_inv()`.

## Integration points
The suite name is `"cmdline"` and registration uses `kunit_test_suite(cmdline_test_suite)`. The Makefile builds it via `obj-$(CONFIG_CMDLINE_KUNIT_TEST) += cmdline_kunit.o`.

## Risks
Some lead/tail integer tests use random numeric prefixes, so failures should still report deterministic parser shape but not a fixed whole input string. The range fixture arrays are compact and rely on `r[0]` as count according to `get_options()` convention.

## Test/build signals
Passing requires expected parser return codes, pointer offsets, count values, expanded ranges, and validation-only behavior. Build success requires `CONFIG_CMDLINE_KUNIT_TEST`.
