# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.leap/nonmembers/comparison.pass.cpp

## Purpose
Tests comparisons for `std::chrono::leap_second`, including comparisons against other leap seconds and `sys_time` values.

## Important APIs/Data Structures
Uses comparison helper APIs `AssertOrderReturn` and `testOrder`, synthetic leap seconds from `test_chrono_leap_second.h`, real tzdb leap seconds, and `std::strong_ordering`.

## Control Flow
`test_comparison` checks return types and order relations for `leap_second` vs `leap_second`, `leap_second` vs `sys_seconds`, and `sys_seconds` vs `leap_second`. `main` runs constexpr synthetic checks and runtime checks on the first two real leap seconds.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, cassert, `test_macros.h`, `test_comparisons.h`, and `test_chrono_leap_second.h`.

## Integration Points
Validates comparison operators used for sorted leap-second vectors and algorithms over tzdb data.

## Risks
The test depends on real tzdb leap seconds being sorted and having at least two entries. It only asserts a less-than case.

## Test/Build Signals
Passing confirms comparison operator return types and ordering semantics by leap-second date.
