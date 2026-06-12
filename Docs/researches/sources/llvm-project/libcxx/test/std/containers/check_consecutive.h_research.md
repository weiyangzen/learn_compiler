# Research: sources/llvm-project/libcxx/test/std/containers/check_consecutive.h

## Purpose
Defines a reusable assertion helper that checks an ordered set contains consecutive integer values, verifies each value with `find`, erases it, and confirms the set is empty at the end.

## Important APIs/Data Structures
- Source size: 47 lines.
- Exercised API surface: `erase`, `find`, `empty`, `iterator`
- `std::set` with iterator, comparator, allocator, node-handle, and observer types as required by the specific test

## Control Flow
The header exports reusable helpers; callers instantiate the templates or call the functions from neighboring libc++ tests.
Assertion profile: 7 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <cassert>, <set>, <stddef.h>
- Local libc++ test helpers: none directly included

## Integration Points
This is included by other libc++ container tests and has no standalone lit entry point.

## Risks
- Weakening the helper would let downstream container tests pass with incorrect ordering or erasure behavior.

## Test/Build Signals
- Header-only helper; signal comes from downstream tests that include and instantiate it.
