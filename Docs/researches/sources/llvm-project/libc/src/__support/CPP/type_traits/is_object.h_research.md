# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_object.h

## Purpose
Defines `cpp::is_object` and `is_object_v`, treating scalar, array, union, and class types as object types.

## Important APIs/Data Structures
`is_object<T>` derives from `bool_constant<is_scalar_v<T> || is_array_v<T> || is_union_v<T> || is_class_v<T>>`; `is_object_v<T>` exposes the value.

## Control Flow
Compile-time composition only: include constituent traits, evaluate their `_v` constants, and publish a single boolean constant.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/bool_constant.h", #include "src/__support/CPP/type_traits/is_array.h", #include "src/__support/CPP/type_traits/is_class.h", #include "src/__support/CPP/type_traits/is_scalar.h", #include "src/__support/CPP/type_traits/is_union.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
