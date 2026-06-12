# Research: sources/llvm-project/libc/src/stdbit/stdc_first_trailing_zero_ull.h

## Purpose
Declares the `stdc_first_trailing_zero_ull` stdbit wrapper for `first_trailing_zero` on `unsigned long long` values.

## Important APIs/Data Structures
The API is `unsigned stdc_first_trailing_zero_ull(unsigned long long value)` inside LIBC_NAMESPACE_DECL.

## Control Flow
No executable control flow is present; this header contributes the namespaced prototype used by the matching implementation and entrypoint registration.

## Dependencies
Includes "src/__support/macros/config.h".

## Integration Points
The stdbit CMake matrix lists this header with the matching source and helper dependency family.

## Risks
Header signature drift would break the generated CMake entrypoint or public stdbit ABI for this width.

## Test/Build Signals
Build signal is successful compilation of the matching add_entrypoint_object.
