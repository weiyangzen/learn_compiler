# Research: sources/llvm-project/libclc/clc/include/clc/geometric/unary_decl.inc

## Purpose
libclc CLC header/include fragment for `unary_decl.inc` declarations and macro expansion.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: None visible in this file.
- Defines/macros: None visible in this file.
- CLC or declaration symbols observed: `__CLC_VECSIZE_OR_1`, `_CLC_OVERLOAD`, `_CLC_CONST`, `_CLC_DECL`, `__CLC_GEOMETRIC_RET_GENTYPE`, `__CLC_GENTYPE`, `__CLC_SCALAR_GENTYPE`, `__CLC_FUNCTION`.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: None visible in this file.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
