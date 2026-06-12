# Research: sources/llvm-project/libc/src/stdio/asprintf.h

## Purpose
This header declares LLVM libc's `asprintf` entrypoint and its modular printf companion symbol. It provides the public implementation signature used by both normal and modular object files.

## Important APIs/Data Structures
- Declares `int asprintf(char **__restrict s, const char *__restrict format, ...)`.
- Declares `int __asprintf_modular(...)` for configurations that split modular printf support into a separate symbol.
- Uses `LIBC_NAMESPACE_DECL` from `config.h`.

## Control Flow
There is no runtime control flow. The include guard and namespace declaration expose function prototypes to implementation and build targets.

## Dependencies
The only direct dependency is LLVM libc macro configuration. The function signatures depend on C varargs ABI and the caller-owned output pointer convention for allocated printf strings.

## Integration Points
Included by `asprintf.cpp`, `asprintf_modular.cpp`, and stdio build targets. Public headers and redirector machinery use these declarations to bind the exported entrypoint.

## Risks
The two declarations must stay ABI-compatible. Any mismatch in restrict qualifiers, varargs placement, or symbol naming would break the modular build or public call boundary.

## Test/Build Signals
Header compilation in both modular and non-modular printf builds is the main build signal. API tests should call `asprintf` and, where exposed internally, ensure the modular symbol formats and allocates consistently.
