# Research: sources/linux/arch/mips/math-emu/ieee754dp.c

## Purpose
This file supplies the common double-precision classification, signaling-NaN quieting, rounding, and final packing logic shared by all software-emulated DP operations.

## Important APIs/Data Structures
Important entry points are `ieee754dp_class()`, `ieee754dp_nanxcpt()`, and `ieee754dp_format()`. Internally it uses `ieee754dp_get_rounding()`, double-precision hidden-bit macros, and the per-thread emulated CSR for rounding mode and exception state.

## Control Flow
The file first classifies unpacked values, identifies signaling NaNs according to legacy or 2008 mode, and provides a helper that both raises `IEEE754_INVALID_OPERATION` and quiets the NaN payload. `ieee754dp_format()` then takes an extended mantissa with guard/round/sticky bits, handles denormal flushing, underflow, inexact rounding, overflow, and the final choice between denormal, normal, zero, max, or infinity encodings.

## Dependencies
It depends on `ieee754dp.h` for the internal unpacking macros and on the shared IEEE754 CSR contract for rounding and exception state. Visible compile-time dependencies include `<linux/compiler.h>`, `"ieee754dp.h"`.

## Integration Points
Every DP arithmetic helper funnels its final result through `ieee754dp_format()`, so this file is the packing/exception policy anchor for add/sub/mul/div/convert operations. The debug dump helper and conversion routines also depend on the class logic defined here.

## Risks
The risks are concentrated in the rounding and exception rules: tiny-after-rounding behavior, 2008 NaN-mode semantics, and the exact point where underflow becomes sticky. Any mistake here globally skews DP results even if the arithmetic core in other files is correct.

## Test/Build Signals
Build confidence comes from successful linkage of DP operations against these common helpers. Runtime confidence comes from correct exception flag setting and bit-for-bit result agreement on DP overflow, underflow, denormal, and signaling-NaN cases.
