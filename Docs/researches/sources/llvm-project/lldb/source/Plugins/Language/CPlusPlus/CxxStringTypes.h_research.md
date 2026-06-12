# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CxxStringTypes.h

## Purpose
Declares shared C++ character/string summary-provider APIs used across LLDB's C++ formatter implementations.

## Important APIs/data structures
The public surface consists of TypeSummaryImpl-compatible provider functions for char8_t, char16_t, char32_t, wchar_t strings and scalars, GetWCharByteSize, and the templated StringBufferSummaryProvider over StringPrinter::StringElementType.

## Control flow
This header has no runtime control flow. It defines the formatter contracts that implementation files satisfy: callers pass a ValueObject, Stream, TypeSummaryOptions, optional location ValueObjectSP, size, and prefix token; implementations return whether they could format the value.

## Dependencies
Includes lldb-forward, StringPrinter, CompilerType, Stream, TypeSummary, ValueObject, and LLVM FormatAdapters. It is consumed by CxxStringTypes.cpp plus standard-library formatter files.

## Integration points
Acts as the common bridge from library-specific string layout extractors to LLDB's generic StringPrinter machinery. LibCxx.cpp, LibStdcpp.cpp, and MsvcStl.cpp all depend on these declarations.

## Risks
Template declarations must stay synchronized with explicit instantiations in CxxStringTypes.cpp. Changing signatures breaks formatter registration and downstream library-specific providers.

## Test/build signals
Header-only build signal is successful compilation of every C++ formatter TU including it. Runtime tests should indirectly cover all declarations through registered char, wchar, string, and string_view summaries.
