# Research: sources/linux/lib/tests/util_macros_kunit.c

## Purpose
This KUnit suite validates `find_closest()` and `find_closest_descending()` across representative ascending and descending arrays.

## Important APIs/Data Structures
The file uses `FIND_CLOSEST_RANGE_CHECK()` and `FIND_CLOSEST_DESC_RANGE_CHECK()` macros to assert that every integer in a contiguous input range maps to an expected index. Test arrays model common driver tables, including power-of-two-ish tables, watchdog timeout tables, arithmetic progressions, unsigned arrays, and arrays containing negative values.

## Control Flow
`test_find_closest()` walks many value ranges against ascending arrays and checks the selected closest index. `test_find_closest_descending()` repeats the same coverage with reversed arrays and expected reversed indexes. Each macro loops over all values in a small range and asserts the helper result.

## Dependencies
The file depends on KUnit and `linux/util_macros.h`.

## Integration Points
It registers suite `util_macros.h` through `kunit_test_suites()`. It is a direct consumer of utility macros used by drivers to choose closest supported hardware settings.

## Risks
Tie-breaking, signed/unsigned comparisons, and monotonic progression assumptions are the key risk areas. The tests deliberately include arrays that previously exposed bugs and arrays that are merely sorted rather than exponentially spaced.

## Test/Build Signals
Passing KUnit execution indicates closest-index selection behaves consistently for ascending and descending sorted tables over many boundary ranges.
