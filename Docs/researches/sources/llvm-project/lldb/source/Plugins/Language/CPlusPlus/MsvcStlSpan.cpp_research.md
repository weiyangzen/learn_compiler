# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlSpan.cpp

## Purpose
Implements synthetic children for MSVC STL std::span.

## Important APIs/data structures
Defines MsvcStlSpanSyntheticFrontEnd, IsMsvcStlSpan, and MsvcStlSpanSyntheticFrontEndCreator. Important fields are _Mydata, optional _Mysize, static extent _Span_extent_type::_Mysize, element type, element size, and m_num_elements.

## Control flow
Update resets state, reads _Mydata, derives pointee type and byte size, stores the data pointer, and reads runtime _Mysize or static extent from the first direct base class. GetChildAtIndex computes _Mydata + idx * element_size and creates an indexed child. Name lookup parses bracket indices.

## Dependencies
Depends on MsvcStl.h, FormattersHelpers, ConstString, ValueObject, LLVM ErrorExtras, and optional handling.

## Integration points
Registered for MSVC span so non-owning contiguous views expose indexed children in LLDB.

## Risks
Static extent extraction depends on MSVC's _Span_extent_type base layout. Invalid span pointers, missing size fields, zero element sizes, or absent pointee type cause empty display.

## Test/build signals
No local tests. Validate dynamic and static spans, empty spans, invalid pointers, and child index lookup under MSVC STL.
