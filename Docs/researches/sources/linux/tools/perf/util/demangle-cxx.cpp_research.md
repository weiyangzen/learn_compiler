# Research: sources/linux/tools/perf/util/demangle-cxx.cpp

## Purpose
`demangle-cxx.cpp` provides a C-linkage wrapper for C++ symbol demangling. It selects the available backend at compile time and returns a newly allocated demangled name or `NULL`.

## Important APIs/Data Structures
- Public function `cxx_demangle_sym(const char *str, bool params, bool modifiers)` is exported with `extern "C"`.
- Backends are selected in order: libbfd `bfd_demangle()`, libiberty `cplus_demangle()`, C++ ABI `abi::__cxa_demangle()`, or no support.
- `DMGL_PARAMS` and `DMGL_ANSI` flags request function parameters and modifiers for libbfd/libiberty backends.

## Control Flow
The wrapper computes demangle flags when the chosen backend supports them, calls that backend, and returns its allocated string. The `__cxa_demangle` path ignores the `params` and `modifiers` booleans because that API does not expose the same formatting flags.

## Dependencies
- Optional `HAVE_LIBBFD_SUPPORT`, `HAVE_CPLUS_DEMANGLE_SUPPORT`, and `HAVE_CXA_DEMANGLE_SUPPORT`.
- Includes C++ ABI headers only when needed and Linux compiler annotations for unused parameters.

## Integration Points
- Declared by `demangle-cxx.h` for C callers in perf symbol display code.
- Shares the caller-owned allocation convention with Java and OCaml demanglers.

## Risks
- Formatting differs by backend, especially argument/modifier control.
- The caller must free non-NULL results with the appropriate C allocator contract used by the backend.
- When no backend is enabled, demangling silently returns `NULL`.

## Test/Build Signals
- Build with each supported demangler backend and with none.
- Test Itanium ABI names with `params` and `modifiers` combinations, verifying callers preserve original symbols on `NULL`.
