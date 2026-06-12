# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_tree_tag.hpp

## Purpose
This file defines the marker tag used to identify native tree-based wrappers in PBDS generic formatting and dispatch code.

## Important APIs/Data Structures
- Empty tag type `native_tree_tag`.

## Control Flow
- None; it is a compile-time marker only.

## Dependencies
- No nontrivial dependencies.

## Integration Points
- Applied as `container_category` by wrappers such as `native_map`, `native_set`, and `native_multimap`.
- Used by associative `string_form` to choose native formatting.

## Risks
- Its meaning depends entirely on convention in downstream template dispatch.

## Test/Build Signals
- No direct tests.
- Correct behavior is inferred from successful template selection in dependent code.
