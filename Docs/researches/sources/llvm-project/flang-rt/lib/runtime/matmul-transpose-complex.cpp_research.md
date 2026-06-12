# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose-complex.cpp

## Purpose
`matmul-transpose-complex.cpp` instantiates fused `MATMUL-TRANSPOSE` for standard complex-involving operand combinations.

## Important APIs/Data Structures
- `FOREACH_MATMUL_COMPLEX_PAIR(macro)`: standard complex pair table.
- Complex kinds covered are 4 and 8, mixed with integer, unsigned, real, and complex operands.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` from `matmul-transpose.h`.

## Control Flow
The macro table is expanded once for allocating result entry points and once for direct-result entry points. Generated functions use the fused transpose helper to avoid materializing `TRANSPOSE(x)`.

## Dependencies
The file includes `matmul-transpose.h` and relies on the same target-independent standard complex type support as the ordinary complex MATMUL instantiation file.

## Integration Points
Compiler-lowered fused transpose operations involving COMPLEX(4) or COMPLEX(8) link against these symbols.

## Risks
Complex arithmetic and result typing are delegated to shared templates; mistakes in the macro table are likely to appear as missing symbols. The fused operation is a transpose, not conjugate transpose, so tests must not expect conjugation.

## Test/Build Signals
Tests should cover complex-complex and mixed real/integer/complex operands, direct and allocating variants, and explicit comparison to `MATMUL(TRANSPOSE(x), y)`.
