# Research: sources/linux/tools/perf/util/llvm-c-helpers.h

## Purpose
Declares the C ABI for optional LLVM-based symbolization helpers used by perf C sources.

## Important APIs/Data Structures
Defines `struct llvm_a2l_frame` with `filename`, `function`, `line`, and `symbol_size`, plus C-linkage functions `llvm_addr2line()`, `llvm_name_for_code()`, and `llvm_name_for_data()`.

## Control Flow
C callers allocate an array of frames, call `llvm_addr2line()`, consume the number of found frames, and free returned filename/function strings as required by implementation conventions. Name helpers return allocated symbol-name strings for code or data addresses.

## Dependencies
Depends on perf `u64`, `linux/compiler.h`, and a forward declaration of `struct dso`; C++ linkage is hidden behind `extern "C"` guards.

## Integration Points
This header is the bridge between C perf symbol code and the C++ implementation in `llvm-c-helpers.cpp`.

## Risks
Memory ownership of strings must be consistently followed by callers. The ABI must remain C-compatible despite the C++ implementation. Frame array bounds are caller-provided and must be honored.

## Test/Build Signals
Build validation includes C and C++ translation units including this header. Runtime validation checks addr2line and name lookup through the LLVM backend without C++ symbol leakage into C callers.
