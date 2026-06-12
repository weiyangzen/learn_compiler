# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/Utility/Utility.h

## Purpose
This header declares instrumentation-runtime utility APIs shared by sanitizer plugins. In this subset it exposes a helper for selecting the preferred ASan module and the correct history-PC interpretation mode.

## Important APIs and Data Structures
The exported API is `GetPreferredAsanModule(const Target &target)`, returning `std::tuple<lldb::ModuleSP, HistoryPCType>`. `ModuleSP` identifies a preferred runtime module for expression symbol resolution, and `HistoryPCType` tells history-thread code whether saved PCs represent calls or returns.

## Control flow
The header only declares the helper. The documented contract states that Darwin targets may have both OS-provided sanitizer support and locally built compiler-rt runtimes; the helper searches the target for a local `libclang_rt` ASan dylib and otherwise returns null.

## Dependencies
The header includes `<tuple>`, `lldb/lldb-forward.h`, and `lldb/lldb-private-enumerations.h`. It relies on a forward-declared `Target` from LLDB private headers and exposes LLDB pointer aliases and enum types.

## Integration points
Consumers use this helper before evaluating sanitizer utility expressions or constructing sanitizer history threads. It centralizes Darwin-specific ASan selection logic so report retrievers do not each duplicate target image scanning.

## Risks
The API is ASan-specific despite the generic `Utility` name, so future instrumentation helpers may need clearer grouping or naming. Callers must understand the meaning of the returned `HistoryPCType`; using the wrong mode can shift symbolicated frames.

## Test/Build Signals
Build signals are successful inclusion by `Utility.cpp` and report retriever code. Tests should validate the declared behavior through sanitizer report retrieval on Darwin and non-Darwin targets.
