# Research: sources/linux/arch/alpha/lib/divide.S

## Purpose
Implements generic software integer division and remainder helpers for Alpha, which lacks hardware divide instructions.

## Important APIs/Data Structures
- Macro-selected exported entry symbols: unsigned `ufunction` (`__divqu`/`__remqu` or 32-bit variants) and signed `sfunction`.
- Preprocessor selectors: `DIV`, `REM`, `INTSIZE`, `LONGIFY`, `SLONGIFY`, `GETSIGN`.
- Uses nonstandard ABI: dividend in `$24`, divisor in `$25`, result in `$27`.

## Control Flow
The unsigned path normalizes operands, left-shifts the divisor and mask until it brackets the dividend, then walks the mask back down bit-by-bit, subtracting when the divisor fits and accumulating quotient or remainder as selected by macros. The signed path saves caller state, takes absolute values, calls the unsigned helper, then reapplies the correct sign to quotient or remainder before returning.

## Dependencies
- Linux export support.
- Build-time assembler flags from the Alpha lib Makefile choose quotient vs remainder and 32-bit vs 64-bit variants.

## Integration Points
- Compiler-generated runtime helpers for division and modulus resolve to the symbols built from this source unless EV6 replacements are selected.

## Risks
- The ABI is compiler-runtime-specific and unlike normal C calls; misuse outside the expected helper context would fail silently.
- Macro-driven multi-output assembly is compact but easy to break across variants.
- Division-by-zero behavior simply falls through with the initialized state rather than trapping here, so caller expectations matter.

## Test/Build Signals
- Build should emit the four unsigned/remainder object variants with different `AFLAGS`.
- Runtime validation is correct compiler-generated divide/mod behavior in both 32-bit and 64-bit cases.
