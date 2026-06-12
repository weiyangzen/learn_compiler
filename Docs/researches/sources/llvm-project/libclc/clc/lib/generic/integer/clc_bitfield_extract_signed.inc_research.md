# Research: sources/llvm-project/libclc/clc/lib/generic/integer/clc_bitfield_extract_signed.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_bitfield_extract_signed`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_bitfield_extract_signed`.
- The main symbol vocabulary is `__clc_bitfield_extract_signed`, `__CLC_S_GENTYPE`, `__CLC_GENTYPE`, `__CLC_U_GENTYPE`, `__CLC_AS_U_GENTYPE`, `__CLC_GENSIZE`, `__CLC_AS_S_GENTYPE`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_S_GENTYPE`.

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
