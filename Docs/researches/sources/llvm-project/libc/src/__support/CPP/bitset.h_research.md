# Research: sources/llvm-project/libc/src/__support/CPP/bitset.h

## Purpose
Implements a minimal fixed-size bitset for libc internals.

## Important APIs/Data Structures
`cpp::bitset<NumberOfBits>` provides `set`, `reset`, `test`, `flip`, `set_range`, and equality. Storage is an array of `size_t` words.

## Control Flow
Operations compute a word index and bit mask. `set_range` handles single-word and multi-word ranges with split shifts to avoid full-width shift surprises.

## Dependencies
Depends on `<stddef.h>` and libc macros.

## Integration Points
Useful for small internal masks where the full standard `std::bitset` is unavailable.

## Risks
Rejects zero-sized bitsets and has unchecked indices. `flip` may set padding bits beyond `NumberOfBits`, affecting equality only consistently if both instances follow same operations.

## Test/Build Signals
CMake target `bitset`; tests should cover word-boundary ranges and equality after flips/resets.
