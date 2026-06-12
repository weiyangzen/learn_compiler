# Research: sources/gcc/libstdc++-v3/src/libbacktrace/backtrace-rename.h

## Purpose
Applies symbol renaming to imported libbacktrace and demangler entry points so the internal stacktrace support does not leak generic `backtrace_*` or `cplus_demangle_*` names into the application namespace.

## Important APIs/Data Structures
Its entire API surface is the macro map from upstream names to `__glibcxx_*` names, including alloc/init/query helpers like `backtrace_create_state`, `backtrace_pcinfo`, `backtrace_syminfo`, decompression/vector helpers, and demangling entry points such as `cplus_demangle_v3` and `java_demangle_v3`.

## Control Flow
There is no runtime control flow. At preprocessing time this header rewrites symbol identifiers before imported sources are compiled, ensuring the linked objects expose libstdc++-scoped names instead of upstream defaults.

## Dependencies
It depends on being force-included by the libbacktrace build rules so every imported source sees the renames consistently. The renamed identifiers correspond to symbols defined in imported `libbacktrace` and `libiberty` sources.

## Integration Points
This header is a key integration shim between libstdc++ and the borrowed backtrace implementation. It works together with `Makefile.am`/`Makefile.in` include flags and the shortname object-prefix scheme to keep symbols private and collision-free.

## Risks
If the rename list lags upstream symbol additions, new exported names can leak. Partial application is also dangerous: every imported translation unit must see the same renames or the build will fail with missing or duplicate symbols.

## Test/Build Signals
Successful stacktrace builds and absence of namespace collisions are the practical signals. The file itself has no tests, so failures usually appear as link conflicts or unexpected exported symbols.
