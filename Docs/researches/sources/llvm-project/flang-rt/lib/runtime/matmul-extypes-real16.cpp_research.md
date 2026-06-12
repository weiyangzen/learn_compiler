# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-extypes-real16.cpp

## Purpose
`matmul-extypes-real16.cpp` conditionally instantiates ordinary `MATMUL` for REAL(16) and COMPLEX(16) operand combinations.

## Important APIs/Data Structures
- Guard: `#if HAS_LDBL128 || HAS_FLOAT128`.
- Macro tables expressed directly through repeated `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE` calls.
- Covered categories include integer, real, and complex standard kinds interacting with kind 16.

## Control Flow
When a 128-bit real representation is available, the file emits allocating and direct-result symbols for standard integer with real/complex kind 16, real kind 16 with standard integer/real/complex, and complex kind 16 with standard integer/real/complex.

## Dependencies
The source includes `matmul.h`, which supplies the generated functions and type/result rules. Target macros determine whether any symbols are emitted.

## Integration Points
This source fills the runtime ABI for front-end-lowered MATMUL calls involving REAL(16) or COMPLEX(16). It complements the REAL(10) extended-type file for targets with multiple extended real kinds.

## Risks
The guard must align with `CppTypeFor` availability. Some targets may distinguish long double 128 from IEEE float128; result behavior depends on the runtime type mappings. Missing unsigned kind-16 interactions are handled in the Int16 extended file, not here.

## Test/Build Signals
Builds with 128-bit real support should expose these symbols. Tests should cover REAL(16), COMPLEX(16), mixed standard-kind operands, direct-result descriptors, and disabled-kind builds.
