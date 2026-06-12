# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_ignoreset.cpp

## Purpose
Implements the fixed-size set of stack IDs used to remember where TSan ignore regions were enabled.

## Important APIs/Data Structures
The implementation covers `IgnoreSet::IgnoreSet`, `Add`, and `At` plus the static `kMaxSize` definition.

## Control Flow
Adding a stack ID ignores duplicates and silently drops new entries when the set reaches 16 elements. `At` validates bounds and returns the stored stack ID.

## Dependencies
Depends on `tsan_ignoreset.h` and checks from TSan definitions.

## Integration Points
Used by TSan ignore/suppression reporting to carry a bounded list of ignore-origin stacks.

## Risks
The fixed cap can lose additional ignore origins. There is no synchronization inside the set; it is expected to be used in owning thread/report contexts.

## Test/Build Signals
Build signal is linkage of the static constant and methods. Runtime signal is correct deduplication and bound checks in ignore-set tests.
