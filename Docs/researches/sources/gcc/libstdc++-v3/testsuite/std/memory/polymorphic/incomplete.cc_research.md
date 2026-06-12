# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/polymorphic/incomplete.cc

## Purpose
Compile-only coverage that move assignment, swap, and move construction remain viable when the erased type is incomplete.

## Important APIs/Data Structures
- Key APIs: `std::polymorphic`.
- Local helper types/aliases: `Incomplete`.

## Control Flow
The file is compile-only and relies on top-level declarations, static assertions, and `dg-` directives instead of a runtime `main()`.

## Dependencies
- Headers: `<memory>`.

## Integration Points
This file integrates with the C++26 `std::polymorphic` implementation, allocator test scaffolding, and erased-base/derived models to validate value semantics under type erasure.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do compile` in C++26 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
