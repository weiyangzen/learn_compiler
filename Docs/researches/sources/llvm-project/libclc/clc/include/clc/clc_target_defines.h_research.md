# Research: sources/llvm-project/libclc/clc/include/clc/clc_target_defines.h

## Purpose
Centralizes target feature and architecture preprocessor definitions for libclc headers.

## Important APIs/Data Structures
- Include guard macros: `__CLC_CLC_TARGET_DEFINES_H__`.
- Includes: None visible in this file.
- Defines/macros: `__CLC_CLC_TARGET_DEFINES_H__`, `__CLC_MAX_WORK_GROUP_SIZE`, `__CLC_MIN_NATIVE_SUB_GROUP_SIZE`, `__CLC_MAX_WORK_GROUP_SIZE`, `__CLC_MIN_NATIVE_SUB_GROUP_SIZE`, `__CLC_MAX_NUM_WORK_GROUPS`.
- CLC or declaration symbols observed: `__CLC_CLC_TARGET_DEFINES_H__`, `__CLC_MAX_WORK_GROUP_SIZE`, `__CLC_MIN_NATIVE_SUB_GROUP_SIZE`, `__CLC_MAX_NUM_WORK_GROUPS`.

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
