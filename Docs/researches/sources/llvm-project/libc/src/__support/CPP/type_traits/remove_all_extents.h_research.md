# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/remove_all_extents.h

## Purpose
Removes every array extent from an array type.

## Important APIs/Data Structures
Uses builtin `__remove_all_extents` when available; fallback recursively specializes `T[]` and `T[N]`; `remove_all_extents_t` returns the final element type.

## Control Flow
Preprocessor chooses builtin or recursive template peeling until a non-array primary case is reached.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/type_identity.h", #include "src/__support/macros/config.h", #include <stddef.h> // size_t

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
