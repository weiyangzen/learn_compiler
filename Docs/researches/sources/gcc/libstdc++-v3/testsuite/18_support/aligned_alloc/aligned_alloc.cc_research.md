# Research: sources/gcc/libstdc++-v3/testsuite/18_support/aligned_alloc/aligned_alloc.cc

## Purpose
This runtime test checks that `std::aligned_alloc` returns storage aligned to the requested boundary when the platform advertises the facility.

## Important APIs/Data Structures
The key API is `std::aligned_alloc`, plus `std::free` and a `reinterpret_cast<std::uintptr_t>` alignment check in `test01()`.

## Control Flow
At runtime the test calls `std::aligned_alloc(256, 1)` when `_GLIBCXX_HAVE_ALIGNED_ALLOC` is defined, verifies the returned pointer is 256-byte aligned if non-null, then frees it.

## Dependencies
Dependencies are `<cstdlib>`, `<cstdint>`, `<testsuite_hooks.h>`, and the feature macro `_GLIBCXX_HAVE_ALIGNED_ALLOC`.

## Integration Points
It covers the standard library wrapper around the platform aligned-allocation facility and ensures the public API meets its alignment promise.

## Risks
The test intentionally does not insist on non-null because allocation semantics for size/alignment edge cases are platform-dependent. It therefore validates alignment only when allocation succeeds.

## Test/Build Signals
Run signal: // { dg-do run { target c++17 } }; // { dg-require-cstdint "" }; // { dg-require-effective-target hosted }.
