# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxSpan.cpp

## Purpose
Implements synthetic children for libc++ std::span with dynamic or static extent.

## Important APIs/data structures
Defines LibcxxStdSpanSyntheticFrontEnd and LibcxxStdSpanSyntheticFrontEndCreator. Important fields are __data_/__data, optional __size_/__size, template extent argument, element type, element size, and m_num_elements.

## Control flow
Update resolves the data pointer, pointee type, and element byte size. It reads a runtime size member for dynamic extents or falls back to template argument one for static extents. GetChildAtIndex computes data + idx * element_size. The creator requires a valid type with two template arguments.

## Dependencies
Depends on LibCxx.h, FormattersHelpers, ConstString, ValueObject, LLVM APSInt, ErrorExtras, and optional byte-size extraction.

## Integration points
Registered for libc++ span to expose spans as indexed views without owning storage.

## Risks
Span display depends on valid referenced memory; static extent extraction depends on integral template argument debug info. No bounds check in GetChildAtIndex beyond formatter caller discipline.

## Test/build signals
No local tests. Validate dynamic extent, static extent, empty spans, invalid pointers, and child-name index lookup.
