# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/dynamic-static-initializers-constinit.hpp

## Purpose
This C++20 header test ensures `bugprone-dynamic-static-initializers` does not warn on `constinit` static initialization while still warning on runtime-initialized globals.

## Important APIs/Data Structures
It defines `const_func`, several `constinit` globals and static data members, templates with `constinit` statics, a `thread_local constinit`, inline static members, and a lambda-local static. `runtime_func` and global `e` provide the positive case.

## Control Flow
The only executable flow is simple function calls used in initializers and a template-instantiating helper. The main concern is initializer classification.

## Dependencies
It depends on `%check_clang_tidy` in C++20-or-later mode with `-fno-threadsafe-statics` and `-fno-delayed-template-parsing`.

## Integration Points
It probes `constinit` handling for globals, class statics, templates, thread-local variables, inline variables, lambdas, and late definitions.

## Risks
Incorrectly treating `constinit` as dynamic would create many false positives in headers. Missing the non-constinit runtime initializer would weaken the checker.

## Test/Build Signals
The `RUN` line invokes the dynamic-static-initializers check. Only `int e = runtime_func();` is expected to warn.
