# Research: sources/llvm-project/libc/src/__support/math/fminimum_mag_numbf16.h
## Purpose
`sources/llvm-project/libc/src/__support/math/fminimum_mag_numbf16.h` is an LLVM libc support header for the `fminimum_mag_numbf16` entry point. It provides the bfloat16 specialization of the IEEE 754 minimum-magnitude-number operation inside `LIBC_NAMESPACE_DECL::math`, keeping the public math wrapper small and shareable across libc build targets.
## Important APIs/Data Structures
- Exported API: `LIBC_INLINE constexpr bfloat16 fminimum_mag_numbf16(bfloat16 x, bfloat16 y)`
- Included support headers: `src/__support/FPUtil/BasicOperations.h`, `src/__support/FPUtil/bfloat16.h`, `src/__support/macros/config.h`.
- The important data structures are the floating type itself, `fputil` helper templates/functions reached through the includes, and the namespace/configuration macros that make this header usable in LLVM libc internal builds.
## Control Flow
The function body is intentionally shallow. It accepts the typed arguments, enters the LLVM libc namespace, and returns the result of the underlying FPUtil operation without maintaining local state. The implementation delegates directly to `fputil::fminimum_mag_num(x, y)`. All NaN ordering, signed-zero behavior, rounding, exception, or payload details are therefore centralized in the FPUtil dependency named by the return expression rather than reimplemented here.
## Dependencies
`FPUtil/BasicOperations.h` for min/max, canonical/signaling predicates, and payload helpers; `FPUtil/bfloat16.h` for the bfloat16 type; float16 macro/type declarations; `src/__support/macros/config.h` or related macros for namespace and inline/constexpr configuration.
## Integration Points
This header is the per-type implementation surface consumed by LLVM libc math entry points and tests for `fminimum_mag_numbf16`. It integrates with the internal `math` namespace, uses `LIBC_INLINE`/`constexpr` style for header-only linkage, and maps C-family function naming to reusable `fputil` primitives. Type-specific headers such as float16, bfloat16, and float128 variants also integrate with LLVM libc type macro headers so the same operation family can be exposed only on supported targets.
## Risks
The main risk is semantic drift between this wrapper name and the FPUtil primitive it delegates to: min/max functions differ in NaN propagation, numeric-NaN suppression, magnitude comparison, and signed-zero ordering. Because the wrapper has almost no local logic, include selection and the exact delegated helper are the critical review points. Type availability is another risk for float16, bfloat16, float128, and long double builds, where unsupported target configuration can break compilation even if the algorithm is shared.
## Test/Build Signals
Build validation should compile a translation unit including `sources/llvm-project/libc/src/__support/math/fminimum_mag_numbf16.h` under the relevant LLVM libc target configuration. Behavioral tests should compare `fminimum_mag_numbf16` against its standard contract for ordinary values, `+0/-0`, infinities, quiet NaNs, signaling NaNs where supported, and the specific storage type `bfloat16`. Since this header is header-only, failures usually appear as include/type-resolution errors or as FPUtil semantic regressions surfaced by math unit tests.
