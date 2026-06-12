# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_dl.cpp

## Purpose
This source implements a small dynamic-loader introspection helper for sanitizer runtimes.

## Important APIs/data structures
The only public function is `__sanitizer::DladdrSelfFName()`. On glibc it uses `Dl_info` from `<dlfcn.h>` and the address of `SanitizerToolName` to identify the containing shared object or main program.

## Control flow
On glibc, the function calls `dladdr`; if it succeeds, it returns `info.dli_fname`. On non-glibc or failure, it returns `nullptr`.

## Dependencies
It depends on `sanitizer_dl.h`, `sanitizer_platform.h`, optional glibc `<dlfcn.h>`, and the externally defined `SanitizerToolName`.

## Integration points
Other sanitizer runtime code can call this helper when it needs the path of the library or executable containing sanitizer common state, especially for diagnostics or runtime location logic.

## Risks
The returned path is loader-provided and may be relative or point to the main program for statically linked sanitizers. Non-glibc platforms get no result.

## Test/build signals
Signals include glibc builds linking `dladdr`, non-glibc builds compiling the fallback, and runtime tests that compare the returned filename with the loaded sanitizer object where available.
