# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_dl.h

## Purpose
This header declares sanitizer common dynamic-loader introspection helpers.

## Important APIs/data structures
It declares `__sanitizer::DladdrSelfFName()`, which returns the path to the shared object, or for statically linked sanitizers the main program, containing sanitizer code.

## Control flow
The header has no runtime control flow; it provides the declaration and include guard.

## Dependencies
There are no included headers beyond the guard. The definition is in `sanitizer_dl.cpp`.

## Integration points
Runtime components include this header when they need the sanitizer object's loader filename without depending directly on platform `dladdr` headers.

## Risks
Callers must handle a null return because not all platforms can provide the filename. The comment documents behavior that depends on the implementation and dynamic-loader support.

## Test/build signals
Signals include successful inclusion from C++ sanitizer runtime sources and platform tests that verify null-safe behavior and glibc filename retrieval.
