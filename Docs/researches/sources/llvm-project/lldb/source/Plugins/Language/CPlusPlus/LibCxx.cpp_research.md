# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxx.cpp

## Purpose
Implements many libc++ summary providers and helpers for strings, smart pointers, std::function, ordering categories, iterators, chrono types, and shared/unique pointer synthetic children.

## Important APIs/data structures
Key APIs include isStdTemplate, GetChildMemberWithName, compressed-pair helpers, LibcxxFunctionSummaryProvider, smart/unique pointer summaries and frontends, string/string_view/wstring providers, ordering providers, vector iterator creator, and chrono summary providers. Important structures include LibcxxSharedPtrSyntheticFrontEnd, LibcxxUniquePtrSyntheticFrontEnd, and StringLayout.

## Control flow
Helpers normalize inline namespaces and old/new compressed_pair layouts. Smart pointer code extracts pointer/control fields and counts. String code peels libc++ string representation, detects short vs long modes, validates capacity, and delegates to StringBufferSummaryProvider. Chrono code reads duration reps and formats bounded timestamps. Synthetic frontends Update cached pointer/deleter fields and return named children.

## Dependencies
Depends on LibCxx.h, CxxStringTypes.h, Generic.h, CPPLanguageRuntime, TypeSystemClang, FormatEntity, StringPrinter, TypeSummary, VectorIterator, Target, ValueObject, DataBufferHeap, Endian, Status, Stream, and LLVM error utilities.

## Integration points
This is the central libc++ formatter implementation consumed by registration declarations in LibCxx.h and the C++ language category.

## Risks
Highly ABI-sensitive: member names, compressed-pair layout, string bit encodings, inline namespace spelling, chrono range limits, and target memory validity all matter. Big-endian string support is noted as incomplete.

## Test/build signals
No local tests. Build validates declarations/linkage; runtime tests should cover libc++ strings/string_views, smart pointers, std::function, ordering types, chrono types, old/new ABI layouts, and summary capping.
