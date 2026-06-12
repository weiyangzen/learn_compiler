# Research: sources/llvm-project/libclc/clc/include/clc/clcfunc.h

## Purpose
Defines libclc declaration attributes and helper macros used by most CLC public headers.

## Important APIs/Data Structures
- Include guard macros: `__CLC_CLCFUNC_H_`.
- Includes: None visible in this file.
- Defines/macros: `__CLC_CLCFUNC_H_`, `_CLC_OVERLOAD`, `_CLC_DECL`, `_CLC_INLINE`, `_CLC_CONST`, `_CLC_DEF`, `_CLC_DEF`, `_CLC_GENERIC_AS_SUPPORTED`, `_CLC_DISTINCT_GENERIC_AS_SUPPORTED`, `_CLC_DISTINCT_GENERIC_AS_SUPPORTED`, `_CLC_GENERIC_AS_SUPPORTED`, `_CLC_DISTINCT_GENERIC_AS_SUPPORTED`.
- CLC or declaration symbols observed: `__CLC_CLCFUNC_H_`, `_CLC_OVERLOAD`, `_CLC_DECL`, `_CLC_INLINE`, `_CLC_CONST`, `_CLC_DEF`, `_CLC_GENERIC_AS_SUPPORTED`, `__CLC_PRIVATE_ADDRSPACE_VAL`, `__CLC_GENERIC_ADDRSPACE_VAL`, `_CLC_DISTINCT_GENERIC_AS_SUPPORTED`.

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
