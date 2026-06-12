# Research: sources/linux/tools/perf/util/llvm-c-helpers.cpp

## Purpose
Implements a C-compatible wrapper around LLVM symbolization for perf, providing addr2line and symbol-name lookup for code/data addresses.

## Important APIs/Data Structures
Uses a process-wide `LLVMSymbolizer` from `get_symbolizer()`, `struct llvm_a2l_frame` from the header, and public C-linkage functions `llvm_addr2line()`, `llvm_name_for_code()`, and `llvm_name_for_data()`. Internal helpers extract file/line data and convert LLVM strings to allocated C strings.

## Control Flow
Addr2line obtains inlining info from LLVM for a DSO/address, fills caller-provided frame array up to the requested count, and reports found frames. Name lookup asks LLVM for object symbols, demangles names through perf's `dso__demangle_sym()`, and returns heap strings for code or data symbols.

## Dependencies
Depends on LLVM DebugInfo/Symbolize/Object support, C++ standard library, perf DSO demangling, and the C ABI types declared in `llvm-c-helpers.h`.

## Integration Points
Used as an optional symbolization backend from C perf code when LLVM support is enabled, bridging C callers to C++ LLVM APIs.

## Risks
The static symbolizer has process-wide lifetime and configuration, which can matter for threading or option changes. Returned strings are heap-owned by callers. LLVM exceptions are not used, so errors generally become missing frames/names. Demangling behavior depends on DSO context.

## Test/Build Signals
Build requires compatible LLVM C++ libraries and headers. Runtime signals are file/line inline frames and symbol names for binaries LLVM can parse. Tests should include inlined code, data symbols, missing files, demangled C++ names, and repeated calls.
