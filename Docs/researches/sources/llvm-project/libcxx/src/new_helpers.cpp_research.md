# Research: sources/llvm-project/libcxx/src/new_helpers.cpp

## Purpose
This file provides small `<new>` support definitions: the global `std::nothrow` object when not supplied by libstdc++, and `std::__throw_bad_alloc()` when not supplied by libstdc++-compatible runtimes.

## Important APIs/data structures
The data object is `const nothrow_t nothrow{}` under `#ifndef __GLIBCXX__`. The key helper is `void __throw_bad_alloc()`, which either throws `std::bad_alloc` or aborts with a verbose message when exceptions are disabled.

## Control flow
At compile time, libstdc++ ownership macros decide which definitions are emitted. At runtime, `__throw_bad_alloc()` is a single branch on `_LIBCPP_HAS_EXCEPTIONS`: throw `bad_alloc()` in exception builds or call `_LIBCPP_VERBOSE_ABORT` in no-exception builds.

## Dependencies
The file depends on `<new>` for `nothrow_t` and `bad_alloc`, and `<__verbose_abort>` for the no-exception failure path. Runtime ownership is controlled by `__GLIBCXX__` and `LIBSTDCXX`.

## Integration points
`new.cpp`, allocator internals, PMR resources, and any libc++ component that needs to report allocation failure use `std::__throw_bad_alloc()`. The `std::nothrow` object backs user-facing nothrow allocation syntax and overload resolution.

## Risks
Incorrect conditional ownership can duplicate or omit ABI symbols. In no-exception builds, allocation failure terminates through verbose abort; callers expecting catchable exceptions must be guarded by build configuration. The helper sits in an unversioned `std` namespace block, so namespace/versioning changes are ABI-sensitive.

## Test/build signals
Signals include builds with libstdc++ compatibility macros, no-exception allocation-failure tests, throwing `bad_alloc` tests in normal builds, and symbol checks for `std::nothrow` and `std::__throw_bad_alloc`.
