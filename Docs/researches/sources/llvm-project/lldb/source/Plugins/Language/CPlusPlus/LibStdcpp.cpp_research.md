# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibStdcpp.cpp

## Purpose
Implements libstdc++ summaries and synthetic providers for strings, string_view, vector/map iterators, shared pointers, variants, and comparison category types.

## Important APIs/data structures
Defines LibstdcppMapIteratorSyntheticFrontEnd, LibStdcppVectorIteratorSyntheticFrontEndCreator, shared VectorIteratorSyntheticFrontEnd methods, LibStdcppStringSummaryProvider, LibStdcppStringViewSummaryProvider instantiations, LibStdcppWStringViewSummaryProvider, LibStdcppSharedPtrSyntheticFrontEnd, LibStdcppSmartPointerSummaryProvider, LibStdcppVariantSummaryProvider, and ordering summaries.

## Control flow
Iterator providers unwrap _M_node or _M_current and create item/pair children. String summaries read _M_dataplus._M_p or string_view _M_str/_M_len. Shared pointer code extracts _M_ptr and _M_refcount._M_pi counts. Variant summary reads _M_index/_M_u, handles npos by index size, and prints the active template argument. Ordering summaries map _M_value to names.

## Dependencies
Depends on LibStdcpp.h, LibCxx.h, CxxStringTypes.h, Generic.h, TypeSystemClang, FormattersHelpers, StringPrinter, VectorIterator, Target, DataBufferHeap, Endian, LLDBLog, Status, Stream, ValueObject, and LLVM ErrorExtras.

## Integration points
Central libstdc++ formatter implementation used by the C++ language formatter category and by libstdc++-specific helper files.

## Risks
Several paths hard-code libstdc++ ABI fields and, for map iterators, node-value offsets differing by address size. Count semantics for weak refs and variant npos must match library versions.

## Test/build signals
No local tests. Runtime validation should cover string/string_view encodings, vector/map iterators, shared_ptr/weak_ptr counts, variant active/valueless states, and comparison categories.
