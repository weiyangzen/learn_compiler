# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.subrange/primitives.pass.cpp

## Purpose
This test validates primitive `std::ranges::subrange` operations such as `empty`, `size`, `next`, and `prev` where applicable. It checks basic navigation and observation over the stored endpoints.

## Important APIs/Data Structures
The APIs under test are primitive member functions on `subrange`. Helper aliases from `types.h` provide sized, unsized, forward, and bidirectional scenarios over `globalBuff`.

## Control Flow
The test constructs subranges, invokes primitive operations, and asserts resulting positions, sizes, and emptiness. It includes constant-evaluation checks for supported operations.

## Dependencies
It depends on `<ranges>`, assertions, and `types.h`. Iterator category determines which primitives are available.

## Integration Points
These primitives are the operational surface consumers use after constructing a subrange. They also support higher-level tests for advance and structured binding behavior.

## Risks
Size and endpoint updates can diverge after navigation. Operations must be correctly constrained by iterator category and sized status.

## Test/Build Signals
Compilation and runtime assertion success are required. Failures identify member primitive implementation or constraints problems.
