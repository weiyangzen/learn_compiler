# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose-real.cpp

## Purpose
`matmul-transpose-real.cpp` instantiates fused `MATMUL-TRANSPOSE` for standard real-involving combinations.

## Important APIs/Data Structures
- `FOREACH_MATMUL_REAL_PAIR(macro)`: enumerates integer/unsigned with real, real with integer/unsigned, and real-real pairs.
- Real kinds covered are 4 and 8.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` generate fused transpose ABI symbols.

## Control Flow
The real pair table is expanded for allocating entry points and direct-result entry points. Each generated function dispatches into `MatmulTransposeHelper` from `matmul-transpose.h`.

## Dependencies
The source depends on `matmul-transpose.h`. Extended real kinds are split into target-conditional files.

## Integration Points
This file provides standard real fused-transpose symbols for compiler optimizations or lowering of `MATMUL(TRANSPOSE(...), ...)`.

## Risks
Table drift can leave front-end-lowered combinations unresolved. Because the left operand is treated as transposed by the shared header, tests must distinguish this file's symbols from ordinary MATMUL symbols.

## Test/Build Signals
Runtime tests should compare fused and explicit-transpose behavior for REAL(4), REAL(8), mixed integer/real, unsigned/real, and direct-result calls.
