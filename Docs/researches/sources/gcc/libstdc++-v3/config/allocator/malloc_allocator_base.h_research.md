# Research: sources/gcc/libstdc++-v3/config/allocator/malloc_allocator_base.h

## Purpose
Selects `__gnu_cxx::malloc_allocator` as the implementation base for `std::allocator` on configurations that prefer malloc-backed allocation. It is a thin policy header used while assembling libstdc++'s internal `bits/c++allocator.h` view.

## Important APIs/Data Structures
Defines `std::__allocator_base` as either a C++11 alias template to `__gnu_cxx::malloc_allocator<_Tp>` or a pre-C++11 macro alias. Also conditionally defines `_GLIBCXX_SANITIZE_STD_ALLOCATOR` when AddressSanitizer feature macros are visible.

## Control Flow
Control flow is entirely preprocessor-driven: include `<ext/malloc_allocator.h>`, choose alias form based on `__cplusplus`, then probe sanitizer-related macros and set one feature macro if needed. There are no runtime branches or functions.

## Dependencies
Depends on `<ext/malloc_allocator.h>` and on compiler feature macros such as `__SANITIZE_ADDRESS__` and `__has_feature(address_sanitizer)`.

## Integration Points
Consumed by the allocator configuration layer that builds `std::allocator`. Its alias decision changes which allocator implementation downstream containers inherit from, and the sanitizer macro feeds allocator-specific instrumentation decisions elsewhere in libstdc++.

## Risks
Because this is a configuration hinge, wrong selection changes allocator semantics library-wide. Sanitizer detection is macro-based, so mismatched compiler feature definitions could disable or enable allocator sanitizer handling unexpectedly.

## Test/Build Signals
Build signal: selected during libstdc++ configuration for malloc-based allocator builds. Test signal: relevant coverage would come from allocator/container tests and sanitizer-enabled libstdc++ runs rather than direct standalone tests for this header.
