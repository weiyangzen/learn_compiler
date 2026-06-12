# Research: sources/linux/arch/mips/math-emu/ieee754dp.h

## Purpose
This header is the private double-precision companion to `ieee754.h`, defining DP field sizes, bit helpers, normalization macros, and prototypes for the common formatting helpers.

## Important APIs/Data Structures
Important definitions include `DP_EBIAS`, `DP_EMIN`, `DP_EMAX`, `DP_HIDDEN_BIT`, `DPSIGN`, `DPBEXP`, `DPMANT`, the sticky-shift helpers `XDPSRS` / `XDPSRS1`, denormal normalization macros, `builddp()`, and the prototypes for `ieee754dp_nanxcpt()` and `ieee754dp_format()`.

## Control Flow
There is no runtime control flow besides small inline helpers such as `ieee754dp_finite()` and `builddp()`. The rest of the header is a macro layer that the arithmetic files expand into very low-level bit manipulation code.

## Dependencies
It depends on `ieee754int.h`, which provides the shared class/flush macros and exception helpers used by both precisions. Visible compile-time dependencies include `<linux/compiler.h>`, `"ieee754int.h"`.

## Integration Points
All double-precision arithmetic and conversion sources in `arch/mips/math-emu/` include this header, making it the precision-specific implementation contract for unpacking, normalization, and final value construction.

## Risks
Macro-heavy headers are fragile: a one-bit error in shift widths, hidden-bit constants, or normalization loops would silently poison every DP operation. The assert stubs also mean many invariants exist only as documentation in production builds.

## Test/Build Signals
The main build signal is that every DP math-emulation source compiles and links against these definitions. Runtime confidence comes indirectly from correct behavior of every operation that expands these macros.
