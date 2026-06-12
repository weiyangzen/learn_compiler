# Research: sources/linux/tools/perf/util/demangle-cxx.h

## Purpose
`demangle-cxx.h` declares perf's C++ demangling entry point for C and C++ translation units.

## Important APIs/Data Structures
- `char *cxx_demangle_sym(const char *str, bool params, bool modifiers);`
- The return value is caller-owned and may be `NULL` if the symbol cannot be demangled or no backend is available.

## Control Flow
The header has no runtime flow. Callers include it and invoke `cxx_demangle_sym()`; implementation dispatch is controlled by compile-time backend macros in `demangle-cxx.cpp`.

## Dependencies
- Includes `<stdbool.h>` for C-compatible boolean arguments.

## Integration Points
- Used by perf symbol formatting code that wants C++ names displayed in human-readable form.
- Complements language-specific demanglers for Java and OCaml symbols.

## Risks
- Callers must treat `NULL` as normal and fall back to the original symbol.
- The header does not document allocator details beyond the implementation convention, so callers must follow local perf demangler usage patterns.

## Test/Build Signals
- Compile from both C and C++ callers to verify linkage.
- Demangling tests should confirm original symbol fallback when the function returns `NULL`.
