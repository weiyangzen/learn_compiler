# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_dense_map_test.cpp

## Purpose
This file validates the sanitizer runtime `DenseMap` container, including behavior inherited from LLVM-style dense maps and sanitizer-specific memory sizing constraints.

## Important APIs/Data Structures
It defines `TestDenseMap` constructors for initializer-list and iterator initialization, a `CtorTester` key/value type with custom `CtorTesterMapInfo`, `CountCopyAndMove` instrumentation, and `TestDenseMapInfo` for heterogeneous lookup. APIs under test include `operator[]`, `lookup`, `count`, `find`, `find_as`, `insert`, `try_emplace`, `erase`, `clear`, `swap`, `reserve`, `forEach`, equality comparison, and `getMemorySize`.

## Control Flow
Typed tests run the same map operations over integer, pointer, and non-trivial object key/value pairs. Custom tests then check initializer-list duplicate handling, equality, reserve and constructor sizing, move/copy counts during growth, iterator initialization, heterogeneous lookup, move-preserving `try_emplace`, and incomplete pointer keys.

## Dependencies
The test uses `sanitizer_dense_map.h`, GoogleTest, and STL `initializer_list`, `map`, and `set` as fixtures or reference helpers.

## Integration Points
DenseMap is a shared sanitizer container used by symbolization, metadata, and runtime registries where libc++ may be unavailable. The tests ensure container semantics are available without depending on standard unordered containers.

## Risks
The test encodes bucket-count expectations derived from `GetPageSizeCached()` and dense-map load-factor formulas, so allocator/page-size changes can affect assumptions. Constructor/destructor tracking also makes object-lifetime bugs visible.

## Test/Build Signals
Passing confirms basic container semantics, heterogeneous key lookup, allocation sizing, and non-trivial object lifetime handling for sanitizer DenseMap builds.
