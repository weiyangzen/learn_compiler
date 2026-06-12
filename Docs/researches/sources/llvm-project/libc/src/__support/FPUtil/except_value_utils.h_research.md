# Research: sources/llvm-project/libc/src/__support/FPUtil/except_value_utils.h

## Purpose
Supports lookup tables for exceptional math-function inputs and rounding-sensitive outputs.

## Important APIs/Data Structures
`ExceptValues<T, N>` stores mappings from input bits to toward-zero result plus offsets for upward/downward/tonearest modes; `lookup` and `lookup_odd` return `cpp::optional<T>`. Helpers `round_result_slightly_down/up` adjust near-correct results.

## Control Flow
Lookup scans mappings for exact bit matches, selects output offset based on `quick_get_round`, handles odd-function sign variants, and returns nullopt for normal paths.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FEnvImpl.h", #include "FPBits.h", #include "cast.h", #include "rounding_mode.h", #include "src/__support/CPP/optional.h", #include "src/__support/macros/config.h", #include "src/__support/macros/optimization.h" // LIBC_UNLIKELY, #include "src/__support/macros/properties/cpu_features.h", plus 1 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
