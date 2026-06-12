# Research: sources/gcc/libstdc++-v3/config/allocator/new_allocator_base.h

## Purpose
Selects `std::__new_allocator` as the implementation base for `std::allocator` on configurations that use operator-new-backed allocation. It mirrors the malloc variant but routes through the default new-allocator implementation.

## Important APIs/Data Structures
Defines `std::__allocator_base` as an alias template or macro to `__new_allocator`. Also conditionally sets `_GLIBCXX_SANITIZE_STD_ALLOCATOR` from AddressSanitizer feature macros.

## Control Flow
The header includes `<bits/new_allocator.h>`, chooses the alias style from the language mode, and performs a preprocessor-only sanitizer probe. There is no executable logic.

## Dependencies
Depends on `<bits/new_allocator.h>` plus compiler feature macros used for ASan detection.

## Integration Points
Used by the internal allocator configuration header that determines what `std::allocator` derives from. The sanitizer macro integrates with allocator instrumentation logic in the surrounding library.

## Risks
A wrong base-class selection changes allocation behavior across the standard library. As with the malloc variant, sanitizer handling depends on the compiler exposing the expected detection macros.

## Test/Build Signals
Build signal: enabled when configure chooses the new-allocator-based path. Test signal: allocator conformance tests, container smoke tests, and ASan builds are the practical validation points.
