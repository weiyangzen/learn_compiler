# Research: sources/llvm-project/libclc/clc/lib/generic/conversion/clc_convert_float.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_convert_float`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_abs`, `__clc_fabs`, `__clc_select`, `__clc_nextafter`, `__clc_clamp`, `__clc_nextup`, `__clc_max`, `__clc_nextdown`, `__clc_min`.
- Important macro definitions or required macro names include `__CLC_SRC_MAX`.
- The main symbol vocabulary is `__clc_convert_`, `__clc_abs`, `__clc_fabs`, `__clc_select`, `__clc_nextafter`, `__clc_clamp`, `__clc_nextup`, `__clc_max`, `__clc_nextdown`, `__clc_min`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.
- Selection logic is expressed with OpenCL-style masks, preserving vector predicate semantics.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- Half-precision feature gating can accidentally expose unsupported overloads or miss required conversions.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
