# Research: sources/linux/arch/parisc/math-emu/dbl_float.h

## Purpose
- Defines the double-precision and double-extended manipulation macros used by the PA-RISC math emulator.
- Encodes nearly all low-level double-format arithmetic, normalization, denormalization, comparison, and overflow policy in macro form.

## Important APIs/Data Structures
- Basic field aliases like `Dbl_sign`, `Dbl_exponent`, `Dbl_mantissap1`, `Dbl_mantissap2`, `Dbl_copyfromptr`, and `Dbl_copytoptr` wrap the raw bitfield accessors from `float.h`.
- Shift/alignment helpers such as `Dbl_rightshift`, `Dbl_leftshift`, `Dbl_right_align`, `Dbl_fix_overshift`, and `Dbl_denormalize` implement the bit mechanics for arithmetic and conversions.
- Arithmetic and comparison helpers include `Dbl_addition`, `Dbl_subtract`, `Twoword_add`, `Twoword_subtract`, `Dbl_isequal`, `Dbl_islessthan`, and `Dbl_ismagnitudeless`.
- Result-construction helpers such as `Dbl_setoverflow`, `Dbl_setinfinity*`, `Dbl_setlargest*`, `Dbl_makequietnan`, and `Dbl_normalize` encode IEEE-like exceptional-result policies.
- The extended-precision section defines `DBLEXT_THRESHOLD` and the `Dblext_*`/`Fourword_add` macros used by operations that need a 106-bit mantissa workspace.

## Control Flow
- This header is macro-only, but it injects substantial control flow into arithmetic functions: multi-branch shifts, carry-propagating add/subtract sequences, byte/nibble normalization scans, and rounding/overflow decisions.
- `Dbl_right_align`, `Dbl_denormalize`, and `Dblext_right_align` contain the most complex embedded branches because they must preserve guard/sticky information while shifting across multiple words.
- `Dbl_setoverflow` and `Dblext_denormalize` encode policy decisions based on `Rounding_mode()`, so arithmetic files use the same trap-disabled result rules consistently.

## Dependencies
- Builds on the raw bitfield accessors, exception/status macros, and constants from `float.h`.
- Requires PA-RISC shift helpers like `Shiftdouble`, `Variable_shift_double`, and `Variableshiftdouble` from lower-level headers included indirectly through `float.h`.
- Is included by all double-precision arithmetic and conversion sources in this work item.

## Integration Points
- Forms the shared semantic layer for `dfadd.c`, `dfsub.c`, `dfdiv.c`, `dfmpy.c`, `dfrem.c`, `dfsqrt.c`, and the conversion files.
- Determines how every double-format opcode normalizes results, propagates NaNs/infinities, handles denormals, and rounds ties.
- The double-extended macros connect standard double operations to wider internal accumulators needed by more complex emulation routines.

## Risks
- The header is extremely stateful: many macros mutate arguments in place and assume they are simple variables, not expressions.
- There are explicit assumptions about 32-bit words and shift ranges; violating them would break carry propagation and normalization.
- Because core arithmetic semantics live here, a single macro bug can affect many independent opcodes at once.

## Test/Build Signals
- Build signals are successful expansion of these macros across the double-format emulator files.
- Runtime signals are consistent NaN/overflow/underflow behavior across add, subtract, divide, multiply, remainder, sqrt, and conversions.
- Bugs here would usually present as cross-cutting arithmetic mismatches rather than an isolated single-file failure.
