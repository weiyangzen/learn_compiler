# Research: sources/llvm-project/libclc/clc/include/clc/float/definitions.h

## Purpose
Defines numeric constants and integer/float limit macros for libclc consumers.

## Important APIs/Data Structures
- Include guard macros: None visible in this file.
- Includes: None visible in this file.
- Defines/macros: `FLT_DIG`, `FLT_MANT_DIG`, `FLT_MAX_10_EXP`, `FLT_MAX_EXP`, `FLT_MIN_10_EXP`, `FLT_MIN_EXP`, `FLT_RADIX`, `FLT_MIN`, `FLT_TRUE_MIN`, `FLT_EPSILON`, `FLT_NAN`, `M_LOG210_F`, plus 33 more.
- CLC or declaration symbols observed: None visible in this file.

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
