# Research: sources/llvm-project/libc/src/__support/complex_type.h

## Purpose
Defines the local structural representation of complex values and type traits mapping real floating-point types to C complex types and back.

## Important APIs/Data Structures
- `template <typename T> struct Complex { T real; T imag; };` is the layout carrier used by complex helpers.
- `make_complex<T>` maps real types to `_Complex` or libc cfloat typedefs.
- `make_real<T>` maps complex types back to their real component types.

## Control Flow
- Specializations are provided for float, double, and long double unconditionally.
- Optional float16 and float128 specializations are guarded by libc type-property macros.

## Dependencies
- Depends on `config.h`, `properties/complex_types.h`, and `properties/types.h`.
- Consumes typedefs/macros from generated/public LLVM libc type headers indirectly.

## Integration Points
- Provides the compile-time type vocabulary for `complex_basic_ops.h` and complex math implementation headers.
- The cfloat128 path specifically avoids aliasing when cfloat128 is not the same as complex long double.

## Risks
- Trait coverage is intentionally narrow; unsupported complex types fail at compile time.
- Layout assumptions are external to this file and must align with compiler complex ABI behavior.

## Test/Build Signals
- Compile tests should instantiate all enabled specializations under configurations with and without float16/float128 support.
- ABI-sensitive tests should confirm bit casts preserve real/imag ordering.
