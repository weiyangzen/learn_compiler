# Research: sources/llvm-project/flang/include/flang/Runtime/matmul-instances.inc

## Purpose
Provides the macro-driven list of specialized MATMUL and MATMUL(TRANSPOSE()) type-pair instantiations shared by declaration and implementation headers.

## Important APIs/Data Structures
- Requires caller-defined macros `MATMUL_INSTANCE`, `MATMUL_DIRECT_INSTANCE`, and `MATMUL_FORCE_ALL_TYPES`.
- Defines `FOREACH_MATMUL_TYPE_PAIR` for baseline integer, unsigned, real, complex, and logical kind pairs.
- Adds conditional groups for 128-bit integers, REAL(10), REAL(16), and mixed extended real/complex combinations.
- Undefines required macros at the end.

## Control Flow
There is no runtime control flow. Inclusion expands macro invocations into declarations or definitions selected by the including file. Preprocessor gates include or omit extended-kind combinations based on platform support and `MATMUL_FORCE_ALL_TYPES`.

## Dependencies
Depends on macro definitions and feature macros such as `__SIZEOF_INT128__`, `AVOID_NATIVE_UINT128_T`, `HAS_FLOAT80`, `HAS_LDBL128`, and `HAS_FLOAT128` supplied by including context.

## Integration Points
Included by `matmul.h` and `matmul-transpose.h` to declare specialized entry points. Runtime implementation files can include the same list to define instances, keeping declarations and definitions synchronized.

## Risks
Missing required macros causes preprocessing errors by design. Feature-gated declarations must match implementation gates or link errors occur. The list is large and easy to update inconsistently when adding a new kind or category.

## Test/Build Signals
Build signals include successful preprocessing for all including headers and link availability for every expanded symbol under each feature configuration. Tests should cover representative baseline, logical, 128-bit, REAL(10), and REAL(16) MATMUL cases where supported.
