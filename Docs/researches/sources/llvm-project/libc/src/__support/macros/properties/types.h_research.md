# Research: sources/llvm-project/libc/src/__support/macros/properties/types.h

## Purpose
Detects target scalar type properties and provides internal aliases for optional floating types.

## Important APIs/Data Structures
- Defines long-double shape macros for float64, x86 float80, IEEE float128, and double-double.
- Defines `LIBC_TYPES_FLOAT128_IS_NOT_LONG_DOUBLE`, `LIBC_TYPES_HAS_INT64`, and `LIBC_TYPES_HAS_INT128` when applicable.
- Provides `float16` and `bfloat16` aliases when support headers/types are available.

## Control Flow
- Long-double classification is based on `LDBL_MANT_DIG`.
- Int128 support is disabled on Windows even if `__SIZEOF_INT128__` appears.
- The `bfloat16` alias forwards to `LIBC_NAMESPACE::fputil::BFloat16` after a forward declaration.

## Dependencies
- Depends on float macros, stdint proxy, float16 macros, float128 type header, config, architecture/compiler/cpu/os properties.

## Integration Points
- Used by FP utilities, complex type traits, float formatting, and target-specific math code.
- Bridges public generated type headers and internal libc namespace aliases.

## Risks
- Long-double behavior is platform ABI-sensitive; misclassification affects formatting and math algorithms.
- The global `using bfloat16` alias depends on the forward-declared internal type being defined consistently elsewhere.

## Test/Build Signals
- Build tests should cover platforms with 64-bit, 80-bit, 128-bit, and double-double long double.
- Type availability tests should validate int128, float16, float128, and bfloat16 configurations.
