# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.link/time.zone.link.nonmembers/comparison.pass.cpp

## Purpose
Tests equality and three-way ordering for `std::chrono::time_zone_link`.

## Important APIs/Data Structures
Uses `get_tzdb().links`, `AssertOrderAreNoexcept`, `AssertOrderReturn`, and `testOrder` from comparison test support.

## Control Flow
`main` asserts more than two links exist, verifies comparison operations are no-throw and return `std::strong_ordering`, then checks the first link sorts before the second.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, cassert, `test_macros.h`, and `test_comparisons.h`.

## Integration Points
Guards sorted link-vector invariants and comparison behavior used by database algorithms.

## Risks
Assumes loaded link order is sorted and has enough entries. The test only probes one adjacent ordering relation.

## Test/Build Signals
Passing confirms no-throw comparison API and strong-ordering result type.
