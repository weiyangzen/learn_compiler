# Research: sources/gcc/libstdc++-v3/testsuite/tr2/dynamic_bitset/move.cc

## Purpose
This test validates move construction and move assignment for `std::tr2::dynamic_bitset`, especially the post-move state that libstdc++ chooses to guarantee for the source.

## Important APIs/Data Structures
- `std::tr2::dynamic_bitset<>`.
- `num_blocks()`, `size()`, move constructor, and move assignment.
- `std::move` and `VERIFY`.

## Control Flow
- `test01()` move-constructs `b` from `a`, then checks that `b` preserved the original size and block count and that `a` became empty.
- `test02()` does the same through move assignment.
- `main()` runs both tests.

## Dependencies
- Includes `<tr2/dynamic_bitset>`.
- Includes `<testsuite_hooks.h>`.

## Integration Points
- Complements the copy test by pinning down move behavior that other library code may depend on for efficiency.
- Assumes the moved-from object is normalized to zero size and zero blocks, not merely valid-unspecified.

## Risks
- The source-state checks are stronger than the minimum standard moved-from guarantee, so implementation refactors could break the test even if semantic validity remains.
- It does not check content movement for non-zero bit patterns.

## Test/Build Signals
- `dg-do run { target c++11 }`.
- Failing assertions indicate broken move transfer or moved-from cleanup.
