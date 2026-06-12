# Research: sources/linux/arch/parisc/math-emu/cnv_float.h

## Purpose
- Centralizes macro helpers used by the PA-RISC floating-point conversion routines.
- Encodes bit extraction, rounding, overflow detection, and integer packing/unpacking rules for float-to-fixed and fixed-to-float conversions across single and double formats.

## Important APIs/Data Structures
- Defines fixed-point range limits `SGL_FX_MAX_EXP`, `DBL_FX_MAX_EXP`, and `QUAD_FX_MAX_EXP`.
- Supplies single-to-double and double-to-single conversion helpers such as `Sgl_to_dbl_exponent`, `Sgl_to_dbl_mantissa`, `Dbl_to_sgl_exponent`, `Dbl_to_sgl_mantissa`, and `Dbl_to_sgl_denormalized`.
- Provides inexact/rounding predicates and actions including `Sgl_isinexact_to_fix`, `Sgl_isone_roundbit`, `Dbl_isone_stickybit`, `Sgl_roundnearest_from_*`, and `Dbl_roundnearest_from_*`.
- Defines macros for constructing signed and unsigned integer results from mantissas: `Int_from_*`, `Dint_from_*`, `Duint_from_*`, `Dint_increment`, `Dint_negate`, `Duint_increment`, and related copy helpers.
- `Find_ms_one_bit` is the shared normalization search primitive used by integer-to-float conversion code.

## Control Flow
- This header has no runtime entry points; its macros embed control flow into conversion functions in the `fcnv*` source files.
- The macros consistently split conversion into three phases: derive exponent/mantissa alignment, decide whether discarded bits imply inexact rounding, then apply format-specific tie-breaking and overflow/underflow handling.
- Several macros have multiple branches for exponent ranges, especially `Dbl_to_sgl_denormalized` and the `Dint_from_dbl_mantissa` family, because denormal, cross-word, and “too small” cases need different shifts and sticky-bit rules.

## Dependencies
- Assumes the bitfield and floating-point access macros from `float.h`, `sgl_float.h`, and `dbl_float.h` are already available.
- Uses PA-RISC doubleword shift helpers such as `Shiftdouble` and `Variable_shift_double`.
- Is included directly by `fcnvff.c`, `fcnvfu.c`, `fcnvfut.c`, `fcnvfx.c`, `fcnvfxt.c`, `fcnvuf.c`, and `fcnvxf.c`.

## Integration Points
- Acts as the shared policy layer that keeps rounding and fixed-point packing rules consistent across all conversion operators.
- Its macros feed both signed and unsigned conversion families, so changes here propagate across every `fcnv*` implementation.
- The `Find_ms_one_bit` helper is the bridge from integer normalization into float construction in the fixed-to-float files.

## Risks
- The macros are dense and side-effect-heavy; argument expressions must be simple lvalues or the generated code can behave unexpectedly.
- Many shifts depend on exact exponent ranges and 32-bit word assumptions, so off-by-one errors here would silently corrupt conversion results.
- Because the logic is macro-expanded, debugging or static analysis of conversion bugs becomes harder than with ordinary functions.

## Test/Build Signals
- Build signals are successful preprocessing and compilation of all `fcnv*` translation units that expand these macros heavily.
- Runtime confirmation comes from correct rounding, saturation, underflow, and trap behavior across the conversion opcode matrix.
- Regressions would appear as wrong converted values near format limits, incorrect inexact flags, or mismatched signed/unsigned saturation behavior.
