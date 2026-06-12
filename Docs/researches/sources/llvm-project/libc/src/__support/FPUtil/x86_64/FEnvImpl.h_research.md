# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/FEnvImpl.h

## Purpose
Implements x86 floating point environment operations, selecting x87-only behavior for i386 without SSE and combined SSE/x87 behavior otherwise.

## Important APIs/Data Structures
The file exports libc fenv functions such as `clear_except`, `test_except`, `get_except`, `set_except`, `raise_except`, `enable_except`, `disable_except`, `get_round`, `set_round`, `get_env`, and `set_env`. It uses helpers from `fenv_x86_common.h`, `fenv_mxcsr_utils.h`, and `fenv_x87_utils.h`.

## Control Flow
If SSE is unavailable on i386, it includes the x87-only implementation. Otherwise exceptions are translated to x86 bit positions, applied to MXCSR, and also applied to x87 when `long double` is x86 float80. Environment save/restore copies x87 descriptors and MXCSR into the available `fenv_t` layout, with fallbacks for compact MXCSR-only shapes.

## Dependencies
Dependencies include fenv/stdint/fenv_t headers, libc bit helpers, architecture/compiler/type property macros, optimization macros, and the x87/MXCSR utility headers.

## Integration Points
This is the architecture-specific implementation selected by `FPUtil/FEnvImpl.h` for x86 targets. Math helpers call it to raise/test exceptions and set/query rounding modes.

## Risks
The code supports multiple libc `fenv_t` layouts using `sizeof` branches, so ABI mismatches are a central risk. `raise_except` only updates SSE flags in the combined path, relying on readers to OR x87/SSE state later. MSVC excludes x87 descriptor paths. Reserved MXCSR bits must not be set during restore.

## Test/Build Signals
Tests should cover 32-bit x87-only, SSE, x86 float80 long double, MSVC, compact and full `fenv_t` layouts, default environment reset, exception enable masks, and synchronized rounding between x87 and MXCSR.
