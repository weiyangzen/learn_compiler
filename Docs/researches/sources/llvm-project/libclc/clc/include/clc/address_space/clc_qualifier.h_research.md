# Research: sources/llvm-project/libclc/clc/include/clc/address_space/clc_qualifier.h

## Purpose
Defines address-space qualifier aliases used by CLC headers across OpenCL targets.

## Important APIs/Data Structures
- Include guard macros: `__CLC_ADDRESS_SPACE_CLC_QUALIFIER_H__`.
- Includes: `clc/clcfunc.h`.
- Defines/macros: `__CLC_ADDRESS_SPACE_CLC_QUALIFIER_H__`.
- CLC or declaration symbols observed: `__CLC_ADDRESS_SPACE_CLC_QUALIFIER_H__`, `_CLC_GENERIC_AS_SUPPORTED`, `_CLC_OVERLOAD`, `_CLC_DECL`, `_CLC_CONST`, `__clc_get_fence`, `__clc_to_global`, `__clc_to_local`, `__clc_to_private`.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: `clc/clcfunc.h`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
