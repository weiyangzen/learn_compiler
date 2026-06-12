# Research: sources/linux/tools/perf/util/demangle-java.h

## Purpose
`demangle-java.h` declares the Java symbol demangling interface and flag used by perf symbol formatting.

## Important APIs/Data Structures
- `JAVA_DEMANGLE_NORET` tells the implementation not to prefix the demangled method with its return type.
- `char *java_demangle_sym(const char *str, int flags);` returns a caller-owned demangled string or `NULL`.

## Control Flow
The header has no runtime flow. Callers pass a JVM descriptor-like symbol and optional flags; implementation behavior is in `demangle-java.c`.

## Dependencies
- None beyond the C compiler; the function signature uses only basic C types.

## Integration Points
- Included by Java demangler implementation and perf symbol display code.
- Used alongside C++ and OCaml demangling helpers.

## Risks
- Callers must free successful results and handle `NULL`.
- The flag namespace is small; adding flags requires avoiding collisions with `JAVA_DEMANGLE_NORET`.

## Test/Build Signals
- Compile callers against the header and verify flag behavior with Java demangler tests.
