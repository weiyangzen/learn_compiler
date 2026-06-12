# Research: sources/llvm-project/libc/src/mathvec/expf.h

## Purpose
This header declares the SIMD `expf` vector entry point for LLVM libc mathvec. It separates vector ABI exposure from the generic vector implementation.

## Important APIs/Data Structures
Primary declaration(s): `cpp::simd<float> expf(cpp::simd<float> x)`. The key data structure is `cpp::simd<float>` from `src/__support/CPP/simd.h`.

## Control Flow
No runtime flow appears in the header; it only guards the declaration and imports SIMD/config support.

## Dependencies
Direct includes: `src/__support/CPP/simd.h`, `src/__support/macros/config.h`.

## Integration Points
`mathvec/generic/expf.cpp` includes this header and exports a vector ABI symbol selected by CPU feature macros.

## Risks
Vector ABI shape and symbol naming must remain consistent across CPU-specific builds.

## Test/Build Signals
Build signal is successful compilation of any entrypoint object that includes this header. Test signal should come from the corresponding function tests because this file itself contains declarations only.

