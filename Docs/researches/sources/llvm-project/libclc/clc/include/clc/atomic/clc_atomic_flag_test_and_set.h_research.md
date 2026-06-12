# Research: sources/llvm-project/libclc/clc/include/clc/atomic/clc_atomic_flag_test_and_set.h

## Purpose
Declares libclc atomic flag test-and-set overloads.

## Important APIs/Data Structures
- Include guard macros: `__CLC_ATOMIC_CLC_ATOMIC_FLAG_TEST_AND_SET_H__`.
- Includes: `clc/internal/clc.h`.
- Defines/macros: `__CLC_ATOMIC_CLC_ATOMIC_FLAG_TEST_AND_SET_H__`, `__CLC_DECLARE_ATOMIC_FLAG_TEST_AND_SET`.
- CLC or declaration symbols observed: `__CLC_ATOMIC_CLC_ATOMIC_FLAG_TEST_AND_SET_H__`, `__CLC_DECLARE_ATOMIC_FLAG_TEST_AND_SET`, `_CLC_OVERLOAD`, `_CLC_DECL`, `__clc_atomic_flag_test_and_set`, `_CLC_GENERIC_AS_SUPPORTED`.

## Control Flow
Preprocessor control flow is centered on include guards, feature checks, and shared include fragments; compilation expands these declarations in OpenCL C mode.

## Dependencies
- Header/include dependencies: `clc/internal/clc.h`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
