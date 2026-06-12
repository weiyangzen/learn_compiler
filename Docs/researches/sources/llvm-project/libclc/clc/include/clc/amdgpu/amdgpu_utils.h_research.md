# Research: sources/llvm-project/libclc/clc/include/clc/amdgpu/amdgpu_utils.h

## Purpose
Provides AMDGPU-specific utility declarations or builtins for libclc headers.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: `clc/integer/clc_mul24.h`, `clc/workitem/clc_get_enqueued_local_size.h`, `clc/workitem/clc_get_local_size.h`.
- Defines/macros: None visible in this file.
- CLC or declaration symbols observed: `__clc_amdgpu_workgroup_size`, `__clc_mul24`, `__clc_get_local_size`, `__clc_amdgpu_enqueued_workgroup_size`, `__clc_get_enqueued_local_size`, `__clc_amdgpu_wavesize_log2`.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: `clc/integer/clc_mul24.h`, `clc/workitem/clc_get_enqueued_local_size.h`, `clc/workitem/clc_get_local_size.h`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
