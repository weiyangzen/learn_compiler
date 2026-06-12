# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_same.h

## Purpose
Implements type identity comparison without depending on the standard library.

## Important APIs/Data Structures
Primary `is_same<T, U>` is `false_type`; specialization `is_same<T, T>` is `true_type`; `is_same_v<T, U>` exposes the result.

## Control Flow
Template specialization resolves exact type equality at compile time.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/false_type.h", #include "src/__support/CPP/type_traits/true_type.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
