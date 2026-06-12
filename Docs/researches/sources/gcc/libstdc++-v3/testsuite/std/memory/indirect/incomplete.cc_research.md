# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/incomplete.cc

## Purpose
Compile-only coverage that selected move, swap, comparison, and hash operations remain usable when the pointee type is incomplete.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `Incomplete`, `std`.

## Control Flow
The file is compile-only: it succeeds by parsing or instantiating declarations around `test_relops, test_hash` rather than by executing a runtime harness.

## Dependencies
- Headers: `<memory>`.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do compile` in C++26 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
