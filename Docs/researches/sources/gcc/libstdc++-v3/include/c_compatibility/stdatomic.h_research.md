# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdatomic.h

## Purpose
This header implements a C-compatibility view of `<stdatomic.h>` on top of C++ atomics.

## Important APIs/Data Structures
It requests `__cpp_lib_stdatomic_h` from `<bits/version.h>`, includes `<atomic>` when the feature is available, defines `_Atomic(_Tp)` as `::std::atomic<_Tp>`, and re-exports the `memory_order` enum values, atomic typedef aliases, and the standard atomic free functions such as `atomic_load`, `atomic_compare_exchange_strong`, and `atomic_thread_fence`.

## Control Flow
The file defines `__glibcxx_want_stdatomic_h`, includes `<bits/version.h>`, and checks `__cpp_lib_stdatomic_h`. On success it exposes the C23-compatible facade over `<atomic>`. If the feature macro is absent but `_GLIBCXX_CLANG` is defined, it falls back to `#include_next <stdatomic.h>`.

## Dependencies
Direct dependencies are `<bits/version.h>` and `<atomic>`, with a conditional fallback to the next system `<stdatomic.h>` for Clang-based environments.

## Integration Points
This is the public compatibility layer that depends on `version.h` advertising the header-level feature. It is the handoff point from C-style atomic spelling to libstdc++'s C++ atomic implementation.

## Risks
Availability is controlled by `version.h`, language mode, and configuration macros such as `_GLIBCXX_USE_C99_STDINT` and `_GLIBCXX_USE_CHAR8_T`, so the exported atomic typedef set can vary by target. The Clang fallback means behavior can diverge depending on frontend/toolchain pairing. Because `_Atomic` is a macro alias to `std::atomic`, any mismatch between C23 expectations and C++ atomic semantics would appear here.

## Test/Build Signals
Compile tests should verify header availability, `_Atomic(T)` expansion, typedef visibility, and the free-function API in C++23-and-later builds. Cross-toolchain coverage matters because the Clang fallback path is distinct.
