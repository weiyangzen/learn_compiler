# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibStdcppSpan.cpp

## Purpose
Implements synthetic children for libstdc++ std::span.

## Important APIs/data structures
Defines LibStdcppSpanSyntheticFrontEnd and LibStdcppSpanSyntheticFrontEndCreator. Important fields are _M_ptr, optional _M_extent._M_extent_value, static extent template argument, element type, element size, and m_num_elements.

## Control flow
Update reads _M_ptr, derives pointee type and byte size, caches the start pointer, then reads dynamic extent from _M_extent._M_extent_value or static extent from template argument one. GetChildAtIndex computes _M_ptr + idx * element_size and creates an indexed child.

## Dependencies
Depends on LibStdcpp.h, FormattersHelpers, ConstString, ValueObject, LLVM APSInt, Error, ErrorExtras, and optional handling.

## Integration points
Registered for libstdc++ span types with exactly two template arguments, presenting a non-owning contiguous view as indexed children.

## Risks
Invalid referenced memory, missing extent field/template args, zero element sizes, and stale span pointers all prevent correct display. Update returns reuse on byte-size errors, so callers may retain previous state if not reset elsewhere.

## Test/build signals
No local tests. Validate dynamic and static extents, empty spans, invalid pointers, and index-name lookups under libstdc++.
