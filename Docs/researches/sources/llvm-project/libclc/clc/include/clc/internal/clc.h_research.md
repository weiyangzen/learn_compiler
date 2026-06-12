# Research: sources/llvm-project/libclc/clc/include/clc/internal/clc.h

## Purpose
libclc CLC header/include fragment for `clc.h` declarations and macro expansion.

## Important APIs/Data Structures
- Include guard macros: `__CLC_INTERNAL_CLC_H_`, `cl_clang_storage_class_specifiers`.
- Includes: `clc/clcfunc.h`, `clc/clc_as_type.h`.
- Defines/macros: `__CLC_INTERNAL_CLC_H_`.
- CLC or declaration symbols observed: `__CLC_INTERNAL_CLC_H_`, `__clc_as_type`, `__clc_as_typen`.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: `clc/clcfunc.h`, `clc/clc_as_type.h`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
