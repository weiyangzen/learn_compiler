# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_libbacktrace.cpp

## Purpose
Implements the libbacktrace-backed symbolizer tool and optional C++ demangling support.

## Important APIs/Data Structures
- `CplusV3DemangleData` accumulates demangler callback output when cp-demangle is enabled.
- `SymbolizeCodeCallbackArg` tracks first/last inline frames and count.
- libbacktrace callbacks fill `AddressInfo` or `DataInfo`.
- `DemangleAlloc` returns internal-allocator strings for demangled or original names.

## Control Flow
When libbacktrace is supported, `get` creates a state for `/proc/self/exe` and constructs the tool. `SymbolizePC` first calls `backtrace_pcinfo` for file/line/function info, then falls back to `backtrace_syminfo`. Multiple callbacks append inline `SymbolizedStack` frames. `SymbolizeData` fills symbol name/start/size. Without support, factory returns null and methods fail.

## Dependencies
Depends on libbacktrace headers, optional `demangle.h`, internal allocation, sanitizer platform macros, and public symbolizer structures.

## Integration Points
Participates in `Symbolizer` tool fallback chain and can provide demangling to the common `Demangle` API.

## Risks
The tool hardcodes `/proc/self/exe`, so non-proc or non-Linux-like environments depend on compile guards. Backtrace state is leaked. Data symbolization returns true even if no symbol name was found in the supported path.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should compare libbacktrace PC/global output against external symbolizer output and cover demangling success/failure.
