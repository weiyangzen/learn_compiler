# Research: sources/llvm-project/libc/src/__support/math/fsqrt.h
## Purpose
`sources/llvm-project/libc/src/__support/math/fsqrt.h` is an LLVM libc support header for the `fsqrt` entry point. It provides the double input to float result specialization of the square-root-to-float operation inside `LIBC_NAMESPACE_DECL::math`, keeping the public math wrapper small and shareable across libc build targets.
## Important APIs/Data Structures
- Exported API: `LIBC_INLINE LIBC_CONSTEXPR_DEFAULT float fsqrt(double x)`
- Included support headers: `src/__support/FPUtil/generic/sqrt.h`.
- The important data structures are the floating type itself, `fputil` helper templates/functions reached through the includes, and the namespace/configuration macros that make this header usable in LLVM libc internal builds.
## Control Flow
The function body is intentionally shallow. It accepts the typed arguments, enters the LLVM libc namespace, and returns the result of the underlying FPUtil operation without maintaining local state. The implementation delegates directly to `fputil::sqrt<float>(x)`. All NaN ordering, signed-zero behavior, rounding, exception, or payload details are therefore centralized in the FPUtil dependency named by the return expression rather than reimplemented here.
## Dependencies
`FPUtil/generic/sqrt.h` for sqrt narrowing; header-local declarations only.
## Integration Points
This header is the per-type implementation surface consumed by LLVM libc math entry points and tests for `fsqrt`. It integrates with the internal `math` namespace, uses `LIBC_INLINE`/`constexpr` style for header-only linkage, and maps C-family function naming to reusable `fputil` primitives. Type-specific headers such as float16, bfloat16, and float128 variants also integrate with LLVM libc type macro headers so the same operation family can be exposed only on supported targets.
## Risks
The main risk is semantic drift between this wrapper name and the FPUtil primitive it delegates to: min/max functions differ in NaN propagation, numeric-NaN suppression, magnitude comparison, and signed-zero ordering. Because the wrapper has almost no local logic, include selection and the exact delegated helper are the critical review points. Type availability is another risk for float16, bfloat16, float128, and long double builds, where unsupported target configuration can break compilation even if the algorithm is shared.
## Test/Build Signals
Build validation should compile a translation unit including `sources/llvm-project/libc/src/__support/math/fsqrt.h` under the relevant LLVM libc target configuration. Behavioral tests should compare `fsqrt` against its standard contract for ordinary values, `+0/-0`, infinities, quiet NaNs, signaling NaNs where supported, and the specific storage type `double input to float result`. Since this header is header-only, failures usually appear as include/type-resolution errors or as FPUtil semantic regressions surfaced by math unit tests.
