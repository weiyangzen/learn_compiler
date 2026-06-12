# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/common_test.cpp

## Purpose
This small unit test validates basic utility functions from Scudo's common support layer: power-of-two detection, percentage formatting math, and slow alignment checks.

## Important APIs/Data Structures
The tested APIs are `scudo::isPowerOfTwo`, `scudo::computePercentage`, and `scudo::isAlignedSlow`. `computePercentage` writes integer and fractional components through `uptr *` output parameters and includes the special `0/0` behavior expected by Scudo stats output.

## Control Flow
Each `TEST` enumerates representative edge cases. `IsPowerOfTwo` covers zero, powers of two, and a non-power. `ComputePercentage` checks exact, repeating fractional, rounded-up fractional, and zero-denominator behavior. `IsAlignedSlow` checks a clean aligned address and an off-by-one address.

## Dependencies
The file includes `internal_defs.h`, `common.h`, `mem_map.h`, and `tests/scudo_unit_test.h`. Although `errno`, `string.h`, and `sys/mman.h` are included, this file's active assertions focus on pure common helpers.

## Integration Points
These helpers are used throughout the allocator for size-class math, stats formatting, pointer validation, and alignment-sensitive allocation paths. The tests provide a low-level signal before allocator-specific tests consume the same helpers.

## Risks
The coverage is intentionally narrow and does not stress overflow boundaries, arbitrary alignments, or large numerator/denominator pairs. A change to formatting precision or division behavior in `computePercentage` would be caught only for the listed cases.

## Test/Build Signals
Successful build confirms the common header APIs are visible in the unit test environment. Passing tests confirm expected utility semantics for the representative cases used by higher-level Scudo tests.
