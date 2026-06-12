# Research: sources/linux/lib/test_bitops.c

## Purpose
`test_bitops.c` is a small module that sanity-checks selected bit operation helpers: setting/clearing bits, finding the first set bit, `get_count_order()`, `get_count_order_long()`, and `fns()` performance.

## Important APIs/Data Structures
- `enum bitops_fun` defines representative bit positions and bitmap length.
- `g_bitmap` is a static bitmap under test.
- `order_comb` and `order_comb_long` define expected order results for 32-bit and 64-bit inputs.
- `test_fns()` benchmarks repeated `fns()` calls over random data.
- `test_bitops_startup()` is the module init entry.

## Control Flow
Module init sets several bits in `g_bitmap`, validates count-order helpers against table entries, clears the same bits, verifies `find_first_bit()` reaches the end marker, runs the `fns()` timing loop, and prints completion. Module exit is empty.

## Dependencies
The file depends on bitmap/bitops declarations through included kernel headers, module/init infrastructure, cleanup-managed `kfree`, slab allocation, random bytes, ktime, and printk.

## Integration Points
This is a diagnostic module for core bitops behavior. It is simpler than `test_bitmap.c` and targets lower-level bit helper assumptions used by allocation, masks, bitmap APIs, and many subsystems.

## Risks
Failures are printed with warnings/errors but module init still returns zero unless allocation for the performance buffer fails. The `fns()` test is timing-oriented and does not validate every return value. 64-bit expected cases are compiled only under `CONFIG_64BIT`.

## Test/Build Signals
A normal run logs start, optional `fns` timing, and completion without `get_count_order` warnings or `ERROR: FOUND SET BIT`. Build coverage should include both 32-bit and 64-bit configurations.
