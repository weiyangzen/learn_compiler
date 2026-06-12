# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_detail.h

## Purpose
This header is the configuration spine for the experimental SIMD implementation. It does not implement vector math itself; instead it defines the namespace wrappers, target-feature detection macros, inlining/constexpr policy macros, and backend workaround switches that every other SIMD header compiles against.

## Important APIs/Data Structures
- Namespace macros `_GLIBCXX_SIMD_BEGIN_NAMESPACE` and `_GLIBCXX_SIMD_END_NAMESPACE` establish `std::experimental::parallelism_v2` as the home for the implementation.
- Feature-detection macros advertise available ARM and x86 instruction-set extensions, including NEON, SVE, SSE-family, AVX-family, BMI, FMA, and AVX-512 subsets.
- ABI availability macros such as `_GLIBCXX_SIMD_HAVE_SSE_ABI`, `_GLIBCXX_SIMD_HAVE_FULL_SSE_ABI`, `_GLIBCXX_SIMD_HAVE_AVX_ABI`, and `_GLIBCXX_SIMD_HAVE_FULL_AVX512_ABI` collapse raw feature probes into higher-level ABI enablement signals.
- Behavioral macros `_GLIBCXX_SIMD_INTRINSIC`, `_GLIBCXX_SIMD_ALWAYS_INLINE`, `_GLIBCXX_SIMD_NEVER_INLINE`, `_GLIBCXX_SIMD_NORMAL_MATH`, `_GLIBCXX_SIMD_CONSTEXPR`, `_GLIBCXX_SIMD_USE_CONSTEXPR`, and `_GLIBCXX_SIMD_USE_CONSTEXPR_API` tune code generation and constexpr exposure by compiler/target.
- Convenience macro lists `_GLIBCXX_SIMD_LIST_BINARY`, `_GLIBCXX_SIMD_LIST_SHIFTS`, `_GLIBCXX_SIMD_LIST_ARITHMETICS`, and their `ALL_*` wrappers help generate operator families in other headers.
- Workaround toggles such as `_GLIBCXX_SIMD_WORKAROUND_PR85048`, `_GLIBCXX_SIMD_WORKAROUND_PR90993`, `_GLIBCXX_SIMD_WORKAROUND_PR90424`, `_GLIBCXX_SIMD_WORKAROUND_XXX_1`, `_GLIBCXX_SIMD_WORKAROUND_XXX_3`, `_GLIBCXX_SIMD_FIX_P2TS_ISSUE65`, and `_GLIBCXX_SIMD_FIX_P2TS_ISSUE66` document known compiler/spec issues and let later headers branch around them.

## Control Flow
- Control flow in this file is preprocessor-driven rather than runtime-driven.
- The first stage detects target capabilities from predefined compiler macros and normalizes them into `_GLIBCXX_SIMD_HAVE_*` booleans.
- A second stage derives ABI-level availability macros from those raw feature flags, for example exposing full SSE/AVX/AVX-512 ABI support only when the required subsets are present.
- A hard build guard rejects unsupported AMD64 builds with `#error "Use of SSE2 is required on AMD64"`.
- The final stages choose compiler-specific inlining/constexpr behavior and selectively enable workaround macros based on compiler and target family.

## Dependencies
- Includes `<cstddef>` and `<cstdint>`.
- Depends entirely on compiler predefined macros such as `__ARM_NEON`, `__ARM_FEATURE_SVE_BITS`, `__SSE2__`, `__AVX2__`, `__x86_64__`, and `_GLIBCXX_CLANG`.
- Serves as an upstream dependency for the rest of the experimental SIMD header set; later files assume these macros already exist and branch on them extensively.

## Integration Points
- `simd_builtin.h`, `simd_converter.h`, `simd_fixed_size.h`, and the rest of the experimental SIMD implementation inherit their namespace placement, feature model, and workaround policy from this header.
- Backend-selection code uses the ABI-availability macros here to decide which native register types and implementation classes can be exposed.
- Performance-sensitive helpers in other headers consult the workaround toggles to choose between direct vector operations and safer fallback code sequences.

## Risks
- This file is a single point of truth for target capability detection. If a predefined macro changes spelling or semantics on a compiler version, many downstream code paths can become misconfigured at once.
- Workaround macros encode historical compiler bugs. Removing or broadening one without retesting target/compiler combinations can cause silent performance cliffs or correctness regressions elsewhere.
- The preprocessor model assumes a tight coupling between architecture, compiler, and ABI availability. Emerging targets or nonstandard compiler frontends may not fit those assumptions cleanly.

## Test/Build Signals
- The primary signals are compile-time: correct macro expansion, correct namespace layout, and successful selection of supported ABI backends.
- `__cplusplus >= 201703L` is the outer enablement condition for the header.
- The explicit AMD64/SSE2 `#error` is a direct build-time failure signal when an invalid configuration is attempted.
- There is no runtime logic here, so downstream headers and tests are the practical verification surface: if feature detection is wrong, later SIMD templates typically fail to instantiate or take the wrong backend path.
