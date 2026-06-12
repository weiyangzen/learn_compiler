# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/Utility/Utility.cpp

## Purpose
This file implements a sanitizer utility helper that selects the preferred ASan runtime module for LLDB utility expressions. It mainly handles Darwin, where sanitizer support may come from both a target-loaded compiler-rt runtime and OS-provided libraries.

## Important APIs and Data Structures
The single function is `GetPreferredAsanModule(const Target &target)`, returning `std::tuple<lldb::ModuleSP, HistoryPCType>`. It uses an `llvm::Regex` matching `libclang_rt\.asan_.*_dynamic\.dylib`, iterates over `target.GetImages()`, and returns both the matching module and the history-PC interpretation mode.

## Control flow
The function first checks the target triple and immediately returns `{nullptr, HistoryPCType::Calls}` for non-Darwin targets. On Darwin, it scans loaded images for a compiler-rt ASan dylib. If found, that module is returned and `HistoryPCType::Calls` is selected. If not found, the function returns a null module and `HistoryPCType::ReturnsNoZerothFrame`, reflecting system libsanitizers behavior.

## Dependencies
The implementation depends on `Utility.h`, `lldb/Core/Module.h`, `lldb/Target/Target.h`, target architecture triples, loaded module iteration, file specs, `llvm::Regex`, and `HistoryPCType`.

## Integration points
`ReportRetriever::RetrieveReportData` uses this helper to set preferred symbol contexts for ASan utility expressions. Other sanitizer code can use the returned `HistoryPCType` when building history threads from ASan stack data.

## Risks
The module selection is Darwin-specific and relies on filename pattern matching. If compiler-rt ASan dylib names change, LLDB may fail to prefer the intended module. The function stops at the first matching module, which is reasonable for current runtime loading but does not resolve conflicts if multiple ASan runtimes are present.

## Test/Build Signals
Build validation comes from compiling the utility library. Tests should cover non-Darwin default behavior, Darwin targets with and without a loaded compiler-rt ASan dynamic dylib, and downstream report symbol resolution that changes based on the preferred module.
