# Research: sources/llvm-project/libclc/clc/include/clc/math/clc_lgamma_r_decl.inc

## Purpose
libclc CLC header/include fragment for `clc_lgamma_r_decl.inc` declarations and macro expansion.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: None visible in this file.
- Defines/macros: `__CLC_LGAMMA_R_RET_GENTYPE`.
- CLC or declaration symbols observed: `__CLC_SCALAR`, `__CLC_XCONCAT`, `__clc_lgamma_r_ret_`, `__CLC_GENTYPE`, `__CLC_INTN`, `__CLC_LGAMMA_R_RET_GENTYPE`, `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__clc_lgamma_r_stret`.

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
