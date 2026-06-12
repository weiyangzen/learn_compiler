# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-thread-c++0x.cc

## Purpose
Preserves older exported threading and future-related ABI symbols, including legacy tag objects, `future_category`, and pre-V2 future state classes.

## Important APIs/data structures
- `_GLIBCXX_ASM_SYMVER` macro emits GNU symbol-version aliases.
- `__gnu_cxx::future_category`, `defer_lock`, `try_to_lock`, and `adopt_lock` provide exported legacy data symbols.
- Compatibility classes `__future_base::_State_base` and `_Async_state_common` recreate older layouts and vtables.

## Control flow
- Requires C++11 compilation and rejects gnu-versioned-namespace builds.
- Publishes legacy symbol aliases for future and mutex tag objects when GNU symver support is available.
- Reintroduces old future-state classes only for threaded, shared, sufficiently lock-free builds.
- `_Async_state_common` joins its thread either in `_M_run_deferred()` or destructor paths, depending on TLS support.

## Dependencies
- `<future>`, `<mutex>`, and `<functional>`.
- Gated by shared-library, threading, atomic lock-free, TLS, and symbol-versioning configuration macros.

## Integration points
- Part of `cxx0x_compat_sources` in the parent `src/Makefile.am`.
- Exists entirely for old binary compatibility with pre-refactoring `future`/`mutex` exports.

## Risks
- Old future state layouts are delicate ABI artifacts; accidental changes would break existing binaries.
- Destructor/join behavior is intentionally preserved from old implementations, even if newer designs would differ.

## Test/build signals
- Explicit `-std=gnu++11` build rules are present in `src/Makefile.am`.
- ABI symbol version checks and running older future/mutex binaries against the library are the key validation paths.
