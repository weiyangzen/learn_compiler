# Research: sources/llvm-project/libc/src/__support/FPUtil/aarch64/FEnvImpl.h

## Purpose
Implements floating-point environment operations for non-Darwin AArch64 targets with ARM FP support.

## Important APIs/Data Structures
Defines `FEnv` constants and helpers for FPCR/FPSR rounding, status, and exception-control fields, plus functions `enable_except`, `disable_except`, `get_except`, `clear_except`, `test_except`, `set_except`, `raise_except`, `get_round`, `set_round`, `get_env`, and `set_env`.

## Control Flow
Functions read FPCR/FPSR through ARM special-register access, translate libc FE_* masks to hardware bits, update selected fields, and preserve unrelated control/status bits.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/macros/attributes.h" // LIBC_INLINE, #include "src/__support/macros/config.h", #include "src/__support/macros/properties/architectures.h", #include <arm_acle.h>, #include "hdr/fenv_macros.h", #include "hdr/stdint_proxy.h", #include "hdr/types/fenv_t.h", #include "src/__support/FPUtil/FPBits.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
