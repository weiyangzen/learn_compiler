# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-shlib.c

## Purpose
This test validates BOLT instrumentation and profile-guided optimization of an x86_64 shared library loaded by a separate executable.

## Important APIs and Data Structures
Under `LIB`, the file defines `foo`, recursive `fib`, and `bar`; otherwise it defines a `main` that uses `dlopen`, `dlsym`, and `dlclose` to call `fib` from a supplied library path.

## Control Flow
The test builds the shared library and driver, instruments the `.so`, runs the driver against it, checks that `.so.fdata` exists, optimizes the `.so` with that data, and runs the driver again.

## Dependencies
It depends on `libdl`, shared-library relocation support, BOLT runtime instrumentation for DSOs, and FileCheck.

## Integration Points
It integrates BOLT profile collection with dynamically loaded libraries rather than only executables.

## Risks
The runtime must write fdata for the library and preserve exported symbol lookup. Loader path or `dlsym` failures are direct test failures.

## Test/Build Signals
Signals are file existence for `%t.so.fdata` and output `fib(4) = 3` for both instrumented and optimized libraries.
