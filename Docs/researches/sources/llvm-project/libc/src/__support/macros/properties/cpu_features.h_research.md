# Research: sources/llvm-project/libc/src/__support/macros/properties/cpu_features.h

## Purpose
Detects compile-time CPU features such as FP units, SIMD extensions, FMA, gather, and nearest-int support.

## Important APIs/Data Structures
- Defines feature macros including `LIBC_TARGET_CPU_HAS_SSE2`, `AVX`, `AVX2`, `AVX512F/BW`, ARM FP/NEON/SVE/MOPS, RISC-V FP, GPU FP, FMA variants, gather, nearest-int, and fast float16 ops.
- Feature macros are simple presence defines consumed by downstream conditional compilation.

## Control Flow
- Detection is based on compiler predefined architecture/feature macros and architecture properties.
- Some features imply more general capabilities, such as SSE2 implying float/double FPU and AVX512F/AVX2 implying gather.
- FMA subfeatures are derived from available half/float/double FP capabilities.

## Dependencies
- Depends on `architectures.h`.
- Uses predefined macros from ARM, x86, RISC-V, NVPTX, AMDGPU, and SPIR-V compilers.

## Integration Points
- Used by math, string, and platform-specific optimized code to select implementations.
- Feeds type properties that depend on target CPU floating-point support.

## Risks
- Compile-time feature detection reflects target flags, not runtime CPU dispatch availability.
- Architectures with optional extensions require the build system to pass accurate target feature flags.

## Test/Build Signals
- Target-triple and target-feature matrix builds should verify macro sets for x86, ARM/AArch64, RISC-V, and GPU targets.
- Optimized implementation tests should include builds with and without each expected feature macro.
