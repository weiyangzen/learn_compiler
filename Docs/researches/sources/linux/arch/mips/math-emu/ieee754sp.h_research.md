# Research: sources/linux/arch/mips/math-emu/ieee754sp.h

## Purpose
This header is the private single-precision implementation contract for the MIPS software IEEE754 library.

## Important APIs/Data Structures
Key definitions include `SP_EBIAS`, `SP_EMIN`, `SP_EMAX`, `SP_HIDDEN_BIT`, the sign/exponent/mantissa access macros, sticky-shift helpers like `XSPSRS` and `XSPSRS64`, denormal normalization macros, `buildsp()`, and the prototypes for `ieee754sp_nanxcpt()` and `ieee754sp_format()`.

## Control Flow
There is almost no standalone control flow aside from lightweight inline helpers such as `ieee754sp_finite()` and `buildsp()`. Most of the header is designed to be macro-expanded into tight arithmetic code inside the SP operation files.

## Dependencies
It depends on `ieee754int.h` for the shared class, flush, and exception macros used by the SP implementation files. Visible compile-time dependencies include `<linux/compiler.h>`, `"ieee754int.h"`.

## Integration Points
Every single-precision operation file in this directory includes this header, so it is the bit-level contract for SP unpacking, normalization, sticky shifting, and final result construction.

## Risks
As with the DP companion header, the risk is that tiny macro mistakes have system-wide effect. The header encodes assumptions about hidden-bit position, rounding scratch width, and normal/denormal transitions that every SP operation trusts.

## Test/Build Signals
Build signals are successful preprocessing and compilation of the SP arithmetic sources. Runtime confidence comes indirectly from correct behavior across all SP math-emulation entry points.
