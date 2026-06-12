# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/ctor.copy_move.pass.cpp

## Purpose
Tests copy and move construction of `lazy_split_view`, including cache behavior for input ranges.

## Important APIs/Data Structures
Uses local aliases such as `SplitViewInput`, `InputView`, and forward string-view-based split views from `types.h`.

## Control Flow
The test copies forward and input split views, moves them, compares their bases, then advances an input split view to populate its non-propagating cache and confirms the copied view restarts from the beginning.

## Dependencies
Depends on `<ranges>`, `<cassert>`, and string-view-oriented local helpers in `types.h`.

## Integration Points
Integrates split view object lifetime with non-propagating-cache semantics required for single-pass bases.

## Risks
Risks include copying cached iterator state, moving without preserving the base, or making input-range copies share traversal state incorrectly.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` validate behavior.
