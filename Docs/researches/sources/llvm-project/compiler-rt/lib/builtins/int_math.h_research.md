# Research: sources/llvm-project/compiler-rt/lib/builtins/int_math.h

## Purpose
Internal math shim header that lets compiler-rt floating builtins use compiler-provided math operations without depending directly on libm or `math.h` on most targets.

## Important APIs/Data Structures
Defines `CRT_INFINITY`, classification macros `crt_isfinite`, `crt_isinf`, `crt_isnan`, sign/absolute helpers `crt_copysign*`, `crt_fabs*`, and long-double helpers `crt_fmaxl`, `crt_logbl`, `crt_scalbnl`; it also conditionally defines `f128` variants.

## Control Flow
Preprocessor branches distinguish MSVC without clang from compilers that support builtins. It falls back or errors when finite checks cannot be implemented.

## Dependencies
Depends on compiler builtins such as `__builtin_huge_val`, `__builtin_isfinite`, `__builtin_copysign`, `__builtin_fabs`, `__builtin_fmaxl`, `__builtin_logbl`, and `__builtin_scalbnl`; MSVC uses `<math.h>`/`<stdlib.h>` functions.

## Integration Points
Included by `fp_lib.h` and floating/complex builtins such as `muldc3.c`.

## Risks
Compiler builtin availability varies by GCC/Clang/MSVC version, especially for `__float128`. Accidentally introducing a libm dependency can break low-level runtime packaging.

## Test/Build Signals
Build signal is compile success under supported compiler families. Tests should verify NaN/Inf classification, sign propagation, f128 macro selection, and no unresolved libm symbols in minimal builtins libraries.
