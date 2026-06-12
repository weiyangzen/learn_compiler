# Research: sources/linux/arch/x86/math-emu/shr_Xsig.S

## Purpose
Implements a 96-bit logical right shift for `Xsig` values, optimized for small shift counts.

## Important APIs/Data Structures
- Exports `shr_Xsig(Xsig *arg, unsigned nr)`.
- Directly manipulates the three 32-bit words of an `Xsig`.

## Control Flow
- Splits the shift into cases `<32`, `32..63`, `64..95`, and `>=96`.
- Uses `shrd`/`shr` sequences for the smaller cases and zeroes upper words as they shift out of range.
- Zeroes the entire structure when all bits are shifted away.

## Dependencies
- Includes `fpu_emu.h` for layout macros.

## Integration Points
- Used heavily by the transcendental approximation files to rescale fixed-point squares, products, and correction terms.

## Risks
- This helper discards all shifted-out information with no sticky-bit return, so callers must not use it in places where later rounding needs exact lost-bit knowledge.
- Tied to 32-bit x86 assembly and `Xsig` layout.

## Test/Build Signals
- No direct tests.
- Indirectly exercised anywhere `Xsig`-based polynomial code rescales intermediates.
