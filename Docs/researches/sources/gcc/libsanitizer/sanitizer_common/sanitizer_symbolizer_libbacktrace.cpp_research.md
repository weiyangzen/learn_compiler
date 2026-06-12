# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_libbacktrace.cpp

## Purpose
This file implements a `SymbolizerTool` backed by libbacktrace. It provides in-process symbol and line lookup, plus optional C++ demangling, when the platform and libbacktrace configuration support it.

## Important APIs/Data Structures
The main APIs are `LibbacktraceSymbolizer::get`, `SymbolizePC`, `SymbolizeData`, and `Demangle`. Supporting pieces include `CplusV3DemangleData`, `SymbolizeCodeCallbackArg`, callback functions for `backtrace_pcinfo`/`backtrace_syminfo`, and the shared `DemangleAlloc` helper.

## Control Flow
`get` creates a libbacktrace state for `/proc/self/exe` and leaks it for process lifetime. `SymbolizePC` first tries `backtrace_pcinfo` to recover function/file/line and inline frames; if that yields nothing, it falls back to `backtrace_syminfo`. `SymbolizeData` uses symbol info callbacks to populate global-variable metadata, and `Demangle` optionally invokes the bundled cplus-demangle path.

## Dependencies
It depends on `SANITIZER_LIBBACKTRACE`, libbacktrace headers, optional C++ demangling support, and the sanitizer symbolizer data structures. The implementation is disabled at compile time when libbacktrace would allocate through malloc or is unsupported.

## Integration Points
Platform symbolizer initialization can insert this tool into the symbolizer fallback chain before or after external subprocess tools. In-process demangling here also contributes to the global `Symbolizer::Demangle` behavior.

## Risks
The tool only compares addresses within `/proc/self/exe`-initialized state, so behavior for unusual module layouts depends on libbacktrace internals. State is intentionally leaked, and compile-time disabling means consumers must tolerate the tool returning `nullptr` from `get`.

## Test/Build Signals
Build signals are the feature macros and successful inclusion of libbacktrace headers. Runtime tests should cover file/line recovery, inlined frames, demangling, and graceful fallback when no symbols are available.
