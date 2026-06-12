# Research: sources/gcc/libsanitizer/libbacktrace/backtrace-rename.h

## Purpose
This header renames vendored `libbacktrace` and demangler symbols into `__asan_*` names so libsanitizer can link them privately without polluting or colliding with the application namespace.

## Important APIs/data structures
- It mass-renames core backtrace entry points like `backtrace_create_state`, `backtrace_pcinfo`, and `backtrace_syminfo`.
- It also renames demangler functions such as `cplus_demangle_v3` and related helpers.
- In non-C++ mode it remaps standard C memory/string functions like `memcpy`, `memcmp`, `strcmp`, and `strlen` onto sanitizer-private wrappers such as `__asan_internal_memcpy`.
- It declares the private wrapper prototypes needed by those macro substitutions.

## Control flow
The control flow is all preprocessing. Before vendored C sources are compiled, this header rewrites both global symbol names and selected libc calls so the resulting objects bind to sanitizer-private implementations.

## Dependencies
It depends on the C preprocessor, `<string.h>` in C mode, and the existence of the wrapper functions implemented in `bridge.cc` and sanitizer common internals.

## Integration points
This file is the key namespace-isolation mechanism connecting upstream `libbacktrace` sources with sanitizer-internal helper functions. It is what makes vendored code safe to embed inside sanitizers.

## Risks
Macro-heavy renaming is effective but brittle. Missing one upstream symbol or one libc call site could reintroduce namespace leakage or unwanted libc dependencies. Because behavior changes between C and C++ compilation, source-language boundaries matter.

## Test/build signals
The broad rename table is the main signal that the integration was designed for private embedding. `bridge.cc` in the same subset provides the concrete wrappers required by the C-mode remapping path.
