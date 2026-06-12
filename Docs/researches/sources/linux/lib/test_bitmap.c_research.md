# Research: sources/linux/lib/test_bitmap.c

## Purpose
`test_bitmap.c` is a kernel selftest module for the bitmap API. It validates bitmap mutation, parsing, printing, conversion, iteration, bit-range traversal, read/write helpers, zero-length behavior, and selected performance paths.

## Important APIs/Data Structures
- `KSTM_MODULE_GLOBALS()` and `KSTM_MODULE_LOADERS(test_bitmap)` integrate with kselftest module reporting.
- `exp1`, `exp2`, masks, parse tables, print tables, and cut tables define expected bitmap states.
- `expect_eq_*()` wrappers count total and failed tests while printing source locations.
- Test functions include `test_zero_clear()`, `test_fill_set()`, `test_copy()`, `test_bitmap_region()`, `test_replace()`, `test_bitmap_sg()`, parse/print tests, arr32/arr64 conversion tests, iteration tests, `test_bitmap_cut()`, `test_bitmap_const_eval()`, read/write tests, performance probes, and zero-nbits tests.

## Control Flow
`selftest()` runs a broad sequence of focused test functions. Most tests build an expected bitmap, run one bitmap API, and compare via `bitmap_equal()` or formatted `%*pbl` strings. Parse tests iterate tables of input strings, expected errno values, and expected bitmaps. Iteration tests reconstruct a copy using each iterator macro and compare it to the original. Read/write tests sweep bit offsets and widths, including zero-width and too-wide calls that should not dereference NULL. Performance probes time repeated read/write loops and print timings.

## Dependencies
The file depends on `linux/bitmap.h`, module/init infrastructure, slab allocation, printk, user access headers, ktime, and `tools/testing/selftests/kselftest_module.h`.

## Integration Points
This module is a validation consumer for the generic bitmap API used throughout the kernel. Its kselftest integration reports aggregate totals and failures to the selftest framework.

## Risks
Some tests are architecture-sensitive because `BITS_PER_LONG` affects layout and arr32/arr64 behavior. Performance timings are informational and should not be treated as pass/fail thresholds. This source snapshot includes an apparent duplicated `size_t len` declaration in `test_bitmap_parse()`, which would be a build issue if present in compiled code.

## Test/Build Signals
Successful execution should complete `selftest()` with zero failed tests under kselftest module reporting. Build coverage should include 32-bit and 64-bit configurations, different endian settings, and compiler configurations relevant to `test_bitmap_const_eval()`.
