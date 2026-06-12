# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/tree_remove.pass.cpp

## Purpose
Tests libc++ internal red-black tree removal across a large set of manually constructed tree cases.

## Important APIs/Data Structures
Defines the same minimal `Node` interface expected by `<__tree>` removal helpers and calls `std::__tree_remove` plus `std::__tree_invariant`.

## Control Flow
Multiple test functions construct red-black trees, remove selected nodes in sequence, and assert root header state, parent links, child links, node colors, and invariants after each removal.

## Dependencies
Includes `<__tree>`, `<cassert>`, and `test_macros.h`; marked non-portable by comments.

## Integration Points
Directly covers the removal/rebalancing primitive used by libc++ ordered associative containers.

## Risks
The file is large and internal-layout-sensitive. It validates specific graph outcomes, so legitimate algorithm rewrites with different but valid final shapes could require updates.

## Test/Build Signals
Runtime assertions and `std::__tree_invariant(root.__left_)` after removals are the signals.
