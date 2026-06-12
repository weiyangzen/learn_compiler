# Research: sources/linux/arch/mips/math-emu/ieee754sp.c

## Purpose
This file supplies the common single-precision classification, signaling-NaN quieting, rounding, and final packing logic shared by all software-emulated SP operations.

## Important APIs/Data Structures
Important entry points are `ieee754sp_class()`, `ieee754sp_nanxcpt()`, and `ieee754sp_format()`. Internally it uses `ieee754sp_get_rounding()`, hidden-bit macros, sticky-bit checks, and the per-thread emulated CSR state for rounding mode, NaN mode, and exception accumulation.

## Control Flow
The file classifies raw SP values, determines whether a NaN is signaling under legacy or 2008 rules, provides a helper that both raises invalid-operation and quiets the NaN payload, then implements `ieee754sp_format()` to turn an extended mantissa into a final SP encoding with underflow, inexact, overflow, denormal, and rounding handling.

## Dependencies
It depends on `ieee754sp.h` for precision-specific field constants and on the shared CSR/exception machinery defined in the core IEEE754 headers. Visible compile-time dependencies include `<linux/compiler.h>`, `"ieee754sp.h"`.

## Integration Points
All single-precision arithmetic and conversion helpers feed their completed mantissa/exponent pairs through `ieee754sp_format()`, which makes this file the shared policy engine for SP result packing and exception setting.

## Risks
The subtle part is the exact handling of tiny results, denormal flushing when `nod` is set, and how rounding interacts with underflow/overflow. A bug here would create widespread SP mismatches even if each arithmetic core computed the unrounded mantissa correctly.

## Test/Build Signals
Build signals are successful compilation and linkage of all SP helpers against these common routines. Runtime signals include correct `IEEE754_*` flag setting and correct SP encodings for denormals, infinities, and signaling NaNs.
