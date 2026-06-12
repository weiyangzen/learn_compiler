# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_hash_tag.hpp

## Purpose
This file defines the marker tag used to identify native hash-container adapters in generic PBDS formatting and dispatch code.

## Important APIs/Data Structures
- Empty tag type `native_hash_tag`.

## Control Flow
- None; the tag exists only for compile-time dispatch.

## Dependencies
- No nontrivial dependencies.

## Integration Points
- Used by `string_form` helpers to route native hash wrappers to the native formatter path.
- Attached as `container_category` by wrappers such as `native_hash_map` and `native_hash_set`.

## Risks
- The tag has meaning only by convention; misapplying it to unrelated containers would misroute formatting and test logic.

## Test/Build Signals
- No direct tests.
- Validation is implicit in correct dispatch in dependent templates.
