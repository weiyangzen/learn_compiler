# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/void_t.h

## Purpose
Implements SFINAE-friendly `void_t` without using the standard library.

## Important APIs/Data Structures
`detail::make_void<Ts...>` inherits `type_identity<void>` and `void_t<Ts...>` aliases its `type`.

## Control Flow
Substitution of `Ts...` happens before the alias resolves to `void`, enabling detection idioms.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/type_identity.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
