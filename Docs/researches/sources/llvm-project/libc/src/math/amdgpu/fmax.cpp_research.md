# Research: sources/llvm-project/libc/src/math/amdgpu/fmax.cpp

## Purpose
Implements the AMDGPU `fmax` math entrypoint.

## Important APIs/Data Structures
- Exported functions: `double fmax(double x, double y)`.
- Exports `LLVM_LIBC_FUNCTION` `fmax` for the corresponding scalar type and calls a compiler builtin or simple GPU placeholder logic visible in the body.

## Control Flow
Control flow is straight-line for most functions: pass arguments to `__builtin_*` and return the result. Stubbed gamma functions set the sign output where present and return zero in this GPU subset.

## Dependencies
- Includes: `src/math/fmax.h`, `src/__support/CPP/bit.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`, `__builtin_fmax`.

## Integration Points
`src/math/amdgpu/CMakeLists.txt` registers this file against the public math header for target-specific selection.

## Risks
- GPU builtin availability and libdevice semantics can differ from host math behavior. Placeholder gamma implementations are especially risky if exposed as complete functions.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
