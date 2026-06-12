# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/NaiveStaticVector.h

## Purpose
Defines a deliberately small fixed-capacity sequence container used by adaptor tests to validate container requirements without relying only on `std::vector` or `std::deque`.

## Important APIs/Data Structures
- Source size: 95 lines.
- Exercised API surface: `emplace`, `insert`, `erase`, `size`, `empty`, `move`, `iterator`
- `MoveOnly` helper for move-only element coverage
- `NaiveStaticVector` helper for fixed-capacity custom sequence storage
- Local declarations/concepts: `CapacityError`, `It`, `NaiveStaticVector`, `T`

## Control Flow
Constructors populate fixed storage through repeated insertion; `insert` shifts elements, `erase` compacts them, and iterator access is exposed through wrapped random-access iterators.
Assertion profile: 0 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <cstddef>, <utility>
- Local libc++ test helpers: test_iterators.h, test_macros.h

## Integration Points
This is included by other libc++ container tests and has no standalone lit entry point.

## Risks
- The intentionally naive moved-from state can expose algorithms that assume moved-from containers remain sorted or unique.
- Capacity is fixed, so missing exception handling around insertion can surface as `CapacityError`.

## Test/Build Signals
- Header-only helper; signal comes from downstream tests that include and instantiate it.
