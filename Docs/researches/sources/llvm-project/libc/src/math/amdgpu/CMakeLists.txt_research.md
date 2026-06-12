# Research: sources/llvm-project/libc/src/math/amdgpu/CMakeLists.txt

## Purpose
Registers AMDGPU-specific math entrypoint implementations.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks map math functions to GPU sources and public math headers, generally relying on compiler builtins rather than extra support dependencies.

## Control Flow
CMake enumerates each GPU math operation as a separate entrypoint object for target selection.

## Dependencies
- CMake entrypoints: `ceil`, `ceilf`, `copysign`, `copysignf`, `fabs`, `fabsf`, `floor`, `floorf`, `fma`, `fmaf`, `fmax`, `fmaxf`, `fmin`, `fminf`, `fmod`, `fmodf`; plus 21 more.

## Integration Points
The file integrates the AMDGPU implementation directory with the wider math entrypoint graph.

## Risks
- GPU builtin availability and libdevice semantics can differ from host math behavior. Placeholder gamma implementations are especially risky if exposed as complete functions.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
