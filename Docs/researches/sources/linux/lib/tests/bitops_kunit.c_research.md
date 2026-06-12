# Research: sources/linux/lib/tests/bitops_kunit.c

## Purpose
This KUnit suite verifies common bit operations on kernel bitmaps and order calculation helpers. It covers set, clear, change, test-and-modify operations, and `get_count_order()` behavior across selected 32-bit and 64-bit values.

## Important APIs/data structures
The suite uses `DECLARE_BITMAP`, `bitmap_zero()`, `set_bit()`, `clear_bit()`, `change_bit()`, `test_bit()`, `test_and_set_bit()`, `test_and_clear_bit()`, `test_and_change_bit()`, `find_first_bit()`, `get_count_order()`, and `get_count_order_long()`. Parameter data is stored in `struct bitops_test_case`, `struct order_test_case`, and, on 64-bit builds, `struct order_long_test_case`.

## Control flow
KUnit parameter generators run the same bitmap mutation tests for enum-derived bit positions 4, 7, 11, 31, and 88. Separate parameterized order tests compare count values against expected powers-of-two order results. The 64-bit long order test is compiled only under `CONFIG_64BIT`.

## Dependencies
The file includes `<linux/bitops.h>`, `<linux/module.h>`, and `<kunit/test.h>`. It depends on KUnit array parameter helpers such as `KUNIT_ARRAY_PARAM_DESC()`.

## Integration points
The suite name is `"bitops"` and registration uses `kunit_test_suite(bitops_test_suite)`. The Makefile enables it with `obj-$(CONFIG_BITOPS_KUNIT) += bitops_kunit.o`.

## Risks
The bitmap tests focus on a small set of bit numbers rather than all word-boundary combinations. `int bit_set` receives `find_first_bit()` results even though the helper returns an unsigned long, but the tested length is only 256. Architecture-specific implementations of bitops are covered indirectly through the common API.

## Test/build signals
Passing requires all bit mutations to leave the bitmap empty after cleanup and all order helpers to return expected values. `CONFIG_64BIT` adds extra long-order coverage. Build success requires `CONFIG_BITOPS_KUNIT`.
