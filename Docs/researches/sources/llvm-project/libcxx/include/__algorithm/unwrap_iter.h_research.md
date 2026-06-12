# Research: sources/llvm-project/libcxx/include/__algorithm/unwrap_iter.h

## Purpose
Provides `__unwrap_iter` and `__rewrap_iter`, internal helpers that expose raw contiguous pointers from wrapped contiguous iterators so algorithms can use optimized pointer paths and then convert results back.

## Important APIs/Data Structures
Defines `__unwrap_iter_impl` specializations for non-contiguous and contiguous iterators plus public internal `__unwrap_iter`/`__rewrap_iter`. Important structures are iterator traits, pointer traits, `__to_address`, and constructibility checks for rewrapping.

## Control Flow
For ordinary iterators, unwrap and rewrap are identity operations. For contiguous iterators, unwrap returns the address of the pointed-to element when possible. Rewrap reconstructs the original iterator position by applying pointer distance from the original unwrapped base.

## Dependencies
Depends on config, iterator traits, pointer traits, enable_if/constructibility traits, declval, and move.

## Integration Points
Used by high-performance algorithms such as sort and copy-like routines to operate on raw pointers while preserving public iterator return types. It is central to libc++ contiguous iterator optimization.

## Risks
Rewrapping must preserve exact positions and constness. Empty/end iterators and fancy pointer behavior are subtle. Incorrect contiguous detection can cause invalid raw pointer use.

## Test/Build Signals
Tests should cover raw pointers, `__wrap_iter`/contiguous iterators, custom contiguous iterators, empty ranges, const iterators, and optimized algorithms returning correct wrapped iterators.
