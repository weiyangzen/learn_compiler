# Research: sources/llvm-project/libc/src/mathvec/generic/expf.cpp

## Purpose
This file implements the generic SIMD `expf` mathvec entrypoint and selects the exported vector ABI symbol name based on target CPU feature macros.

## Important APIs/Data Structures
Important API is `LLVM_LIBC_FUNCTION(cpp::simd<float>, expf, (cpp::simd<float> x), LIBC_MATHVEC_EXPF_SYM)`. The key data structure is `cpp::simd<float>`, and the ABI symbol prefixes follow vector-function ABI conventions for AVX512F, AVX2, AVX, SSE2, and ARM NEON.

## Control Flow
Compile-time control flow chooses `LIBC_MATHVEC_EXPF_SYM_PREFIX` from CPU feature macros, composes `LIBC_MATHVEC_EXPF_SYM`, and the runtime function forwards the SIMD argument to `mathvec::expf`.

## Dependencies
Direct includes: `src/mathvec/expf.h`, `src/__support/common.h`, `src/__support/macros/properties/cpu_features.h`, `src/__support/mathvec/expf.h`. It depends on CPU feature macros and `src/__support/mathvec/expf.h` for the vector algorithm.

## Integration Points
`mathvec/generic/CMakeLists.txt` builds this source with `ROUND_OPT` and `FMA_OPT`, making it the vectorized counterpart to scalar math entrypoints.

## Risks
Risks include symbol-name mismatch for vector ABI consumers, incorrect CPU-feature selection, and numerical behavior differences caused by rounded/FMA optimized builds.

## Test/Build Signals
Build signal is successful vector entrypoint compilation for each targeted CPU feature set. Test signal should compare SIMD lanes against scalar/reference expf results and verify exported symbol names where ABI matters.

