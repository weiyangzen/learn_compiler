# Research: sources/llvm-project/libclc/clc/lib/generic/atomic/clc_atomic_def.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_atomic_def`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_HAS_ATOMIC`, `__CLC_CASTTYPE`, `__CLC_AS_RETTYPE`, `__CLC_AS_CASTTYPE`, `__CLC_DEFINE_ATOMIC`.
- The main symbol vocabulary is `__CLC_SCALAR`, `__CLC_FPSIZE`, `__CLC_GENSIZE`, `__CLC_HAS_ATOMIC`, `__CLC_CASTTYPE`, `__CLC_GENTYPE`, `__CLC_AS_RETTYPE`, `__CLC_AS_CASTTYPE`, `__CLC_NO_VALUE_ARG`, `__CLC_DEFINE_ATOMIC`.

## Control Flow
- Wrapper bodies forward directly to an implementation symbol selected by `__CLC_IMPL_FUNCTION`, so runtime behavior lives outside the declaration template.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
