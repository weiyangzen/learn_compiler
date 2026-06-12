# Research: sources/gcc/libstdc++-v3/testsuite/tr2/dynamic_bitset/cmp.cc

## Purpose
This test covers equality, inequality, and ordering for `std::tr2::dynamic_bitset`. It focuses on comparisons between equal-size copies and a resized shorter operand.

## Important APIs/Data Structures
- `std::tr2::dynamic_bitset<>` is the container under test.
- Comparison operators exercised are `==`, `!=`, and `<`.
- `VERIFY` from `testsuite_hooks.h` records pass/fail conditions.

## Control Flow
- `test01()` constructs two equal 100-bit sets, verifies equality, shrinks one to 99 bits, then verifies inequality.
- `test02()` verifies that equal bitsets are not less than each other, then resizes one operand and checks the new ordering relation.
- `main()` runs both test functions.

## Dependencies
- Includes `<tr2/dynamic_bitset>`.
- Includes `<testsuite_hooks.h>` for the `VERIFY` macro.

## Integration Points
- Serves as a direct operator-regression test for the TR2 dynamic bitset implementation.
- Depends on testsuite harness semantics where a failed `VERIFY` aborts the test.

## Risks
- It checks only size-based and copy-based scenarios, not content-heavy ordering cases where both operands have the same size.
- The ordering assertions implicitly encode the library's lexical/size comparison semantics, so any spec interpretation change would require test updates.

## Test/Build Signals
- `dg-do run { target c++11 }` marks it as a runtime C++11 test.
- Failures indicate regression in comparison operator implementations or resize bookkeeping.
