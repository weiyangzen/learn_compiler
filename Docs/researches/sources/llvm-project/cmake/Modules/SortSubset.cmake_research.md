# Research: sources/llvm-project/cmake/Modules/SortSubset.cmake

## Purpose
This module defines `sort_subset`, a helper that orders a subset list according to the order of a full reference list.

## Important APIs/data structures
- Function: `sort_subset(full_list sub_list out_var)`.
- Uses CMake list iteration, `IN_LIST`, and `list(REMOVE_ITEM ...)`.
- Returns the sorted subset through `PARENT_SCOPE`.

## Control flow
- Initializes `result` as the full list.
- Iterates every item in `full_list` and removes items from `result` that are not present in `sub_list`.
- Sets the output variable to the filtered result, preserving the original full-list ordering.

## Dependencies
- Depends only on CMake list semantics.
- Requires `sub_list` elements to be comparable as CMake list items.

## Integration points
- Useful for LLVM project/runtime selection where user-selected components must be processed in canonical dependency order.
- Keeps ordering policy centralized in the caller-provided full list.

## Risks
- Items in `sub_list` that are absent from `full_list` are silently dropped.
- Duplicate handling follows `list(REMOVE_ITEM)`/list semantics and may not preserve duplicates.
- Callers must pass variable names containing lists; quoting mistakes can change list expansion.

## Test/build signals
- Configure signal: returned subset contains only selected known items in canonical order.
- Build signal: dependent project/runtime processing happens in the expected sequence.
