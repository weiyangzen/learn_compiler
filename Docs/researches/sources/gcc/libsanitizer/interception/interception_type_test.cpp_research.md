# Research: sources/gcc/libsanitizer/interception/interception_type_test.cpp

## Purpose
This file is a compile-time validation unit for the internal type aliases exposed by `interception.h`. It ensures sanitizer-defined surrogate types track the real platform ABI closely enough for interceptor signatures.

## Important APIs/data structures
- It uses `COMPILER_CHECK` and `__sanitizer::is_same` from `sanitizer_type_traits.h`.
- It validates that `uptr`, `sptr`, `usize`, `PTRDIFF_T`, and `SIZE_T` match their system equivalents.
- It conditionally checks `SSIZE_T`, `OFF64_T`, and `OFF_T` based on platform and `_FILE_OFFSET_BITS`.
- `INTMAX_T` and `UINTMAX_T` are validated by size rather than exact type identity.

## Control flow
There is no runtime flow. Failure occurs at compile time if a type alias drifts from the platform ABI assumptions baked into the interception macros.

## Dependencies
It depends on `interception.h`, `sanitizer_common/sanitizer_type_traits.h`, and standard headers such as `sys/types.h`, `stddef.h`, and `stdint.h`.

## Integration points
This source is built into `libinterception.la`, so it continuously validates the macro-level ABI assumptions of the interception layer during normal compilation.

## Risks
The comments admit one deliberate compromise: `INTMAX_T` and `UINTMAX_T` are not always exact type matches on Linux, so only size is checked. That means some subtle C++ overload-resolution differences could still exist even when this test passes.

## Test/build signals
This file is itself the clearest explicit test signal in the listed subset. Because it is compiled as part of the library build, type regressions become ordinary build failures rather than latent runtime bugs.
