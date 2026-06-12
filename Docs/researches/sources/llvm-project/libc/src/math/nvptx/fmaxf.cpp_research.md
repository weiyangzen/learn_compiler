# Research: sources/llvm-project/libc/src/math/nvptx/fmaxf.cpp

## Purpose
This file provides the NVPTX-target LLVM libc entrypoint for `fmaxf`. It maps the libc math symbol to a device-compiler builtin or, for currently unsupported gamma-family functions, to a placeholder implementation.

## Important APIs/Data Structures
Important API is `LLVM_LIBC_FUNCTION(float, fmaxf, (float x, float y))`. Inputs and outputs use the scalar C math ABI for the selected precision; `lgamma_r` also accepts a sign pointer.

## Control Flow
Control flow is a direct one-step return of `__builtin_fmaxf(x, y)`. There is no local error handling, range decomposition, or errno path; the target builtin owns numerical behavior.

## Dependencies
Direct includes: `src/math/fmaxf.h`, `src/__support/CPP/bit.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`. The implementation depends on compiler builtins being available and correctly lowered for NVPTX.

## Integration Points
`math/nvptx/CMakeLists.txt` registers this target-specific entrypoint and uses headers from the parent math directory, allowing the target OS/architecture selection to replace generic implementations where appropriate.

## Risks
Numerical conformance is tied to NVPTX builtin semantics. Placeholder gamma/lgamma bodies are an explicit functional gap, and direct casts in `lrint`/`llrint` depend on builtin rounding behavior before conversion.

## Test/Build Signals
Build signal is NVPTX compilation of the entrypoint object. Test signal should include device-side math conformance, builtin lowering checks, and explicit coverage for placeholder functions so unsupported behavior is visible.

