# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose-extypes-real10.cpp

## Purpose
`matmul-transpose-extypes-real10.cpp` conditionally instantiates fused `MATMUL-TRANSPOSE` for REAL(10) and COMPLEX(10) operand combinations.

## Important APIs/Data Structures
- Guard: `#if HAS_FLOAT80`.
- Additional mixed-kind-16 entries under `#if HAS_FLOAT128`.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` from `matmul-transpose.h`.

## Control Flow
On float80 targets, the file emits allocating and direct fused-transpose symbols for kind-10 real/complex operands mixed with standard integer, unsigned, real, and complex operands. If float128 is also available, it adds kind-10/kind-16 real and complex mixtures.

## Dependencies
The implementation depends on `matmul-transpose.h`; all algorithms are in the header. Target macros control whether code is emitted.

## Integration Points
These symbols back optimized lowering of `MATMUL(TRANSPOSE(x), y)` for extended float80 real and complex kinds.

## Risks
The guard and macro table must match front-end support for kind 10. Numerical behavior depends on the platform's float80 representation. Mixed kind-10/kind-16 availability is especially target-sensitive.

## Test/Build Signals
Builds with `HAS_FLOAT80` should instantiate the symbols. Tests should compare fused output against explicit transpose for REAL(10), COMPLEX(10), and available mixed extended-kind cases.
