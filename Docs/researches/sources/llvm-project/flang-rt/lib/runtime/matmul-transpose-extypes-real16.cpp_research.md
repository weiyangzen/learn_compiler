# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose-extypes-real16.cpp

## Purpose
`matmul-transpose-extypes-real16.cpp` conditionally instantiates fused `MATMUL-TRANSPOSE` for REAL(16) and COMPLEX(16) operand combinations.

## Important APIs/Data Structures
- Guard: `#if HAS_LDBL128 || HAS_FLOAT128`.
- Direct repeated `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` calls.
- Covered operands include standard integer, real, complex, and kind-16 real/complex pairs.

## Control Flow
When 128-bit real support exists, the file emits fused transpose allocating and direct-result entry points for kind-16 real/complex interactions with standard numeric kinds and same-kind extended operands.

## Dependencies
The source includes `matmul-transpose.h` for generated function bodies and target kind support.

## Integration Points
This file supplies ABI symbols for compiler-lowered fused transpose MATMUL involving REAL(16) or COMPLEX(16).

## Risks
Target-specific REAL(16) representation must agree across compiler lowering and runtime type mapping. Table omissions show up as link failures on extended-kind targets. The operation remains a plain transpose for complex values.

## Test/Build Signals
Builds should cover both 128-bit-real and no-128-bit-real configurations. Tests should compare fused vs explicit transpose for REAL(16), COMPLEX(16), and mixed standard kinds.
