# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/symbolizer/sanitizer_symbolize.cpp

## Purpose
`sanitizer_symbolize.cpp` implements the C hooks used by sanitizer runtimes for in-process LLVM-based code, data, frame, and demangling symbolization.

## Important APIs/Data Structures
Exported APIs are `__sanitizer_symbolize_code()`, `__sanitizer_symbolize_data()`, `__sanitizer_symbolize_frame()`, `__sanitizer_symbolize_flush()`, `__sanitizer_symbolize_demangle()`, `__sanitizer_symbolize_set_demangle()`, `__sanitizer_symbolize_set_inline_frames()`, and an overriding `__cxa_atexit()`.

## Control Flow
The first symbolization request lazily creates an `llvm::symbolize::LLVMSymbolizer` with configured demangling and address untagging. Each request builds an LLVM printer, invokes the appropriate symbolizer method with an undefined section address, formats into a string, and copies it into the caller buffer with sanitizer `internal_snprintf`.

## Dependencies
It depends on LLVM Symbolize, DIPrinter, Demangle, C stdio/inttypes headers, C++ strings, and the sanitizer internal `internal_snprintf` symbol supplied by the runtime.

## Integration Points
The build script internalizes this code into a self-contained object whose exported C functions are used by sanitizer_symbolizer runtime code instead of launching an external symbolizer.

## Risks
The global symbolizer is intentionally leaked and not thread-guarded here. Section indices are TODO and use `UndefSection`, which may be insufficient for some object formats. `__sanitizer_symbolize_set_demangle()` must run before lazy symbolizer creation. Ignoring `__cxa_atexit` prevents destructor-order crashes but leaks LLVM globals.

## Test/Build Signals
Build signals include the expected exported API list from `build_symbolizer.sh`. Runtime signals include successful inline and non-inline code symbolization, data/frame output fitting caller buffers, flush behavior, demangling success, and no shutdown crashes from LLVM global destruction.
