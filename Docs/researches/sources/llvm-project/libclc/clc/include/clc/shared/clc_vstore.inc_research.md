# Research: sources/llvm-project/libclc/clc/include/clc/shared/clc_vstore.inc

## Purpose
This shared template supports common builtin overload generation for `clc_vstore`. It avoids duplicating declaration, forwarding, scalarization, and address-space handling across libclc headers.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_VSTORE_TY`, `__CLC_VSTORE_NAME`, `__CLC_VSTORE_HALF_NAME`, `__CLC_VSTOREA_HALF_NAME`, `__CLC_VSTORE_DECL`, `__CLC_VSTORE_HALF_DECL`, `__CLC_VSTORE_HALF_DECL_ALL_MODES`.
- The main symbol vocabulary is `__clc_vstore`, `__clc_vstore_half`, `__clc_vstorea_half`, `__CLC_VSTORE_TY`, `__CLC_XCONCAT`, `__CLC_GENTYPE`, `__CLC_VSTORE_NAME`, `__CLC_VECSIZE`, `__CLC_VSTORE_HALF_NAME`, `__CLC_VSTOREA_HALF_NAME`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.
- Half-precision declarations are gated by `cl_khr_fp16` or related `__CLC_FPSIZE == 16` expansion.

## Integration Points
- Shared-template integration is include-driven: caller headers set `__CLC_FUNCTION`, `__CLC_GENTYPE`, and related type macros before including this file.

## Risks
- Half-precision feature gating can accidentally expose unsupported overloads or miss required conversions.
- Double-precision gating must match target extension support or kernels may compile with unavailable APIs.
- Address-space overloads are fragile because pointer qualifiers are part of the OpenCL type contract.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Template coverage should instantiate every legal vector size and relevant address space to catch macro expansion regressions.
