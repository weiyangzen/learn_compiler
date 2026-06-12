# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/Coroutines.h

## Purpose
This header declares LLDB data formatter support for standard C++ coroutine handles. It exposes a summary provider and a synthetic children frontend/factory for `std::coroutine_handle<T>`.

## Important APIs and Data Structures
The exported summary API is `StdlibCoroutineHandleSummaryProvider(ValueObject &, Stream &, const TypeSummaryOptions &)`. `StdlibCoroutineHandleSyntheticFrontEnd` derives from `SyntheticChildrenFrontEnd` and overrides `CalculateNumChildren`, `GetChildAtIndex`, `Update`, and `GetIndexOfChildWithName`. It stores synthetic children in `std::vector<lldb::ValueObjectSP> m_children`. The factory API is `StdlibCoroutineHandleSyntheticFrontEndCreator(CXXSyntheticChildren *, lldb::ValueObjectSP)`.

## Control flow
The formatter system constructs the synthetic frontend through the creator. The frontend updates its cached children from the current coroutine handle value and then services child count, child lookup by index, and child lookup by name requests.

## Dependencies
The header includes LLDB type summary and synthetic formatter interfaces, stream support, and value object declarations. It lives in `lldb_private::formatters`.

## Integration points
`CPlusPlusLanguage.cpp` registers these providers for libc++ and libstdc++ coroutine handle type patterns, and the implementation handles layout/type inference.

## Risks
The header exposes formatter APIs tied to LLDB's raw pointer ownership convention for synthetic frontend factories. It documents support for libc++, libstdc++, and MSVC STL, so implementation changes need to preserve cross-library layout assumptions or registration should be narrowed.

## Test/Build Signals
Build validation is successful inclusion by `Coroutines.cpp` and C++ language formatter registration. Runtime tests should confirm summaries and named synthetic children appear for supported standard-library coroutine handle types.
