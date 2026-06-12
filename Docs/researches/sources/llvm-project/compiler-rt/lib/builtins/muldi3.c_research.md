# Research: sources/llvm-project/compiler-rt/lib/builtins/muldi3.c

## Purpose
Implements the compiler-rt builtin `__muldi3` for 64-bit integer multiplication on targets needing a libcall.

## Important APIs/Data Structures
Exports `COMPILER_RT_ABI` function `__muldi3`. The principal data type is `di_int`; implementation data structures are helper `__muldsi3` and high/low word arithmetic.

## Control Flow
The wrapper performs the minimal operation required by the libcall: shifts or arithmetic are decomposed into word operations where the C type is wider than the target's natural operation, or delegated to a shared template where applicable. Edge cases are handled by branch structure in the file or included template before returning the ABI result.

## Dependencies
Includes `int_lib.h` directly, except floating multiply which defines a precision macro and includes `fp_mul_impl.inc`. Template-based files also depend on `int_div_impl.inc` or `int_mulo_impl.inc`.

## Integration Points
Integrated as a low-level compiler-generated runtime helper; ARM EABI alias `__aeabi_lmul`.

## Risks
Risks are ABI signature drift, incorrect handling of boundary shift counts or signed minimum values, and mismatch with target-specific assembly replacements that may override the generic C object.

## Test/Build Signals
Build signal is successful inclusion in the builtins library for targets requiring this libcall. Tests should compare against compiler/native arithmetic for zero, one, min/max, sign combinations, and boundary shift or overflow cases.
