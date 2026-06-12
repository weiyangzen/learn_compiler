# Research: sources/llvm-project/libcxx/include/__mdspan/default_accessor.h

## Purpose
Defines mdspan's default pointer accessor policy.

## Important APIs/Data Structures
`default_accessor<_ElementType>` exposes `element_type`, `reference`, `data_handle_type`, `offset_policy`, converting constructors, `access(pointer, index)`, and `offset(pointer, index)`.

## Control Flow
After static type validation, `access` returns `p[i]` and `offset` returns `p + i`. There is no stored state.

## Dependencies
Uses `size_t` and type traits for array, abstract, remove-const, and convertibility checks.

## Integration Points
This is the default accessor for `mdspan` and the baseline policy that aligned accessors can convert to/from.

## Risks
Const conversion rules must prevent mutable access through const element accessors. Abstract or array element types are rejected to keep mdspan element semantics well formed.

## Test/Build Signals
Tests should cover default construction, compatible conversions, const propagation, pointer indexing, offset return values, and static assertion failures in negative tests.
