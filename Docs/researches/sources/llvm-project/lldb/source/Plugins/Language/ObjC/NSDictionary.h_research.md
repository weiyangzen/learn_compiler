# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSDictionary.h

## Purpose
This header declares NSDictionary summary and synthetic formatter interfaces and defines an extension registry for additional dictionary-like classes.

## Important APIs/data structures
The main declarations are `NSDictionarySummaryProvider<name_entries>`, extern template instantiations for `true` and `false`, and `NSDictionarySyntheticFrontEndCreator`. `NSDictionary_Additionals` defines matcher classes for full-name and prefix matching, plus vector-based registries for additional summary and synthetic callbacks.

## Control flow
The header has no executable control flow beyond inline factory helpers that create `Full` and `Prefix` matcher instances. Matching behavior is implemented in `NSDictionary.cpp`.

## Dependencies
It depends on LLDB type summary and synthetic APIs, `ConstString`, `Stream`, `ValueObject`, and C++ `map`/`memory`. The formatter callback types come from LLDB data formatter headers.

## Integration points
Formatter registration includes this header to register NSDictionary summaries and synthetic providers. Other plugin code can add entries to `NSDictionary_Additionals` to support private or framework-specific dictionary subclasses without editing the main dispatch logic.

## Risks
The additional formatter registry uses mutable global containers and matcher ownership through `unique_ptr`; misuse can create ordering or lifetime issues. Template declarations must stay synchronized with explicit instantiations in `NSDictionary.cpp`.

## Test/build signals
Build signal is successful template instantiation and linking. Runtime tests should validate full and prefix matcher dispatch for additional formatters and the main dictionary callbacks.
