# Research: sources/llvm-project/libclc/clc/include/clc/integer/gentype.inc

## Purpose
libclc CLC header/include fragment for `gentype.inc` declarations and macro expansion.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: `clc/clcfunc.h`, `clc/utils.h`.
- Defines/macros: `__CLC_GENTYPE`, `__CLC_U_GENTYPE`, `__CLC_S_GENTYPE`, `__CLC_AS_GENTYPE`, `__CLC_CONVERT_GENTYPE`, `__CLC_AS_U_GENTYPE`, `__CLC_CONVERT_U_GENTYPE`, `__CLC_AS_S_GENTYPE`, `__CLC_CONVERT_S_GENTYPE`, `__CLC_GENSIZE`, `__CLC_SCALAR_GENTYPE`, `__CLC_U_SCALAR_GENTYPE`, plus 105 more.
- CLC or declaration symbols observed: `__CLC_GENTYPE`, `__CLC_XCONCAT`, `__CLC_SCALAR_GENTYPE`, `__CLC_VECSIZE`, `__CLC_U_GENTYPE`, `__CLC_U_SCALAR_GENTYPE`, `__CLC_S_GENTYPE`, `__CLC_S_SCALAR_GENTYPE`, `__CLC_AS_GENTYPE`, `__clc_as_`, `__CLC_CONVERT_GENTYPE`, `__clc_convert_`, plus 10 more.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: `clc/clcfunc.h`, `clc/utils.h`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
