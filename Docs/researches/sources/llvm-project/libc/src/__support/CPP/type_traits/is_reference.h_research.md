# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_reference.h

## Purpose
Provides `cpp::is_reference` for lvalue and rvalue references.

## Important APIs/Data Structures
Uses compiler builtin `__is_reference` when available; fallback primary inherits `false_type` and `T&`/`T&&` specializations inherit `true_type`; `is_reference_v` exposes it.

## Control Flow
Preprocessor selects builtin or fallback implementation, then template matching decides the result at compile time.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/bool_constant.h", #include "src/__support/CPP/type_traits/false_type.h", #include "src/__support/CPP/type_traits/true_type.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
