# Research: sources/llvm-project/libclc/clc/lib/generic/integer/clc_clz.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_clz`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_clz`.
- The main symbol vocabulary is `__clc_clz`, `__CLC_GENTYPE`, `__CLC_GENSIZE`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_GENTYPE`, `_CLC_GENSIZE`, `clc_clz`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
