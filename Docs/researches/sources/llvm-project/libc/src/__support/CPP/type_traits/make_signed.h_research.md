# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/make_signed.h

## Purpose
Maps supported integer types to their signed counterparts.

## Important APIs/Data Structures
Primary `make_signed<T>` is declared but undefined; explicit specializations cover char, signed/unsigned standard integer types, and optional `__int128_t`/`__uint128_t`; `make_signed_t` extracts `type`.

## Control Flow
Template specialization dispatches by exact input type. Unsupported types fail during substitution instead of inventing a mapping.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "src/__support/CPP/type_traits/type_identity.h", #include "src/__support/macros/config.h", #include "src/__support/macros/properties/types.h" // LIBC_TYPES_HAS_INT128

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
