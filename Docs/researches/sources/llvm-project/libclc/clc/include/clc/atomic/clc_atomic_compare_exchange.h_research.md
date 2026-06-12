# Research: sources/llvm-project/libclc/clc/include/clc/atomic/clc_atomic_compare_exchange.h

## Purpose
Declares libclc compare-exchange atomic overloads for OpenCL atomic objects.

## Important APIs/Data Structures
- Include guard macros: `__CLC_ATOMIC_CLC_ATOMIC_COMPARE_EXCHANGE_H__`.
- Includes: `clc/internal/clc.h`, `clc/integer/gentype.inc`, `clc/math/gentype.inc`.
- Defines/macros: `__CLC_ATOMIC_CLC_ATOMIC_COMPARE_EXCHANGE_H__`, `__CLC_FUNCTION`, `__CLC_COMPARE_EXCHANGE`, `__CLC_BODY`, `__CLC_BODY`.
- CLC or declaration symbols observed: `__CLC_ATOMIC_CLC_ATOMIC_COMPARE_EXCHANGE_H__`, `__CLC_FUNCTION`, `__clc_atomic_compare_exchange`, `__CLC_COMPARE_EXCHANGE`, `__CLC_BODY`.

## Control Flow
Preprocessor control flow defines CLC template macros, includes a shared declaration fragment, and then undefines local macros so the header can be composed with other declarations.

## Dependencies
- Header/include dependencies: `clc/internal/clc.h`, `clc/integer/gentype.inc`, `clc/math/gentype.inc`.
- Depends on the libclc macro convention around `_CLC_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `__CLC_FUNCTION`, and type-generation include fragments when present.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Macro-template declarations are sensitive to include order, feature guards, vector type coverage, and target-specific OpenCL extensions. Leaked helper macros or missing undefines can break unrelated headers.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
