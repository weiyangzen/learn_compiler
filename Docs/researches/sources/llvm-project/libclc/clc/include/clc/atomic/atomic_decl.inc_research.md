# Research: sources/llvm-project/libclc/clc/include/clc/atomic/atomic_decl.inc

## Purpose
libclc CLC header/include fragment for `atomic_decl.inc` declarations and macro expansion.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: None visible in this file.
- Defines/macros: `__CLC_DECLARE_ATOMIC`, `__CLC_DECLARE_ATOMIC`, `__CLC_DECLARE_ATOMIC`, `__CLC_DECLARE_ATOMIC`.
- CLC or declaration symbols observed: `__CLC_SCALAR`, `__CLC_FPSIZE`, `__CLC_GENSIZE`, `__CLC_NO_VALUE_ARG`, `__CLC_DECLARE_ATOMIC`, `_CLC_OVERLOAD`, `_CLC_DECL`, `__CLC_GENTYPE`, `__CLC_FUNCTION`, `__CLC_RETURN_VOID`, `__CLC_COMPARE_EXCHANGE`, `_CLC_GENERIC_AS_SUPPORTED`.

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
