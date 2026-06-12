# Research: sources/llvm-project/libc/src/__support/FPUtil/arm/sqrt.h

## Purpose
Provides ARM sqrt specializations with generic fallback support.

## Important APIs/Data Structures
Specializes `sqrt<float>` and `sqrt<double>` under ARM architecture and CPU feature macros while including `generic/sqrt.h`.

## Control Flow
Uses hardware sqrt path when CPU macros indicate support, otherwise relies on generic sqrt behavior from the shared template layer.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/common.h", #include "src/__support/macros/config.h", #include "src/__support/macros/properties/architectures.h", #include "src/__support/macros/properties/cpu_features.h", #include "src/__support/FPUtil/generic/sqrt.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
