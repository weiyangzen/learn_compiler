# Research: sources/llvm-project/libc/src/__support/FPUtil/aarch64/fenv_darwin_impl.h

## Purpose
Darwin-specific AArch64 fenv backend using ARM ACLE register access and Darwin `fenv_t` shape.

## Important APIs/Data Structures
Defines `FEnv` and nested `FPState`, constants for rounding/exception bits, conversion helpers between macro masks and status/control words, and the standard fenv operation functions.

## Control Flow
Reads/writes `fpcr` and `fpsr` via `__arm_rsr`/`__arm_wsr`, maps exception flags for status/control, and snapshots/restores them through Darwin's `fenv_t` layout.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/macros/attributes.h" // LIBC_INLINE, #include "src/__support/macros/config.h", #include "src/__support/macros/properties/architectures.h", #include <arm_acle.h>, #include "hdr/fenv_macros.h", #include "hdr/stdint_proxy.h", #include "hdr/types/fenv_t.h", #include "src/__support/FPUtil/FPBits.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
