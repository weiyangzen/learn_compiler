# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-extypes-real10.cpp

## Purpose
`matmul-extypes-real10.cpp` conditionally instantiates ordinary `MATMUL` for REAL(10) and COMPLEX(10) operand combinations.

## Important APIs/Data Structures
- Guard: `#if HAS_FLOAT80`.
- Additional guard: `#if HAS_FLOAT128` for interactions with kind 16.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` generate the exported functions.

## Control Flow
Under float80 support, the file emits standard integer, unsigned, real, and complex combinations where either operand is REAL(10) or COMPLEX(10), plus same-kind REAL(10)/COMPLEX(10) pairs. If float128 support also exists, it emits mixed kind-10/kind-16 real and complex combinations. The same table is expanded for allocating and direct calls.

## Dependencies
All implementation logic is provided by `matmul.h`. Target availability is controlled by the floating-point feature macros exposed through included runtime headers.

## Integration Points
Compiler-lowered MATMUL calls involving extended 80-bit real/complex kinds link to these generated symbols on targets that support them.

## Risks
Kind-10 support is target-specific, so the guard must match front-end lowering. The file is intentionally broad; omissions in mixed kind combinations cause link failures. Numerical behavior follows C++ float80 support and the shared MATMUL kernels.

## Test/Build Signals
Builds on HAS_FLOAT80 targets should instantiate these symbols; builds without it should compile the file without emitting them. Runtime tests should compare REAL(10)/COMPLEX(10) results against expected high-precision values when the target supports the kinds.
