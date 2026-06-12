# Research: sources/linux/arch/m68k/fpsp040/binstr.S

## Purpose
This routine converts a 64-bit binary fraction/integer representation into packed BCD digits. It is a low-level helper used by FPSP decimal conversion code such as `bindec`.

## Important APIs/Data Structures
- `binstr`: sole entry point.
- Working registers `d2:d3`, `d4:d5`, `d1`, `d6`, and `d7`: represent the current fraction, temporary products, the digit under construction, and the odd/even nibble state.
- Labels `loop`, `sec_d`, `first_d`, `end_bstr`: control the repeated multiply-by-10 and packed-digit emission algorithm.

## Control Flow
The routine saves all data registers, initializes `d7` so the first emitted digit lands in the low nibble, and then loops for the requested length. Each iteration copies the fraction, computes `8*x` and `2*x` via shifts and bitfield extracts, adds them to form `10*x`, uses the carry bits as the next decimal digit, and packs one or two digits into output bytes via `a0`. After all digits are emitted it restores registers and returns.

## Dependencies
It depends on the FPSP frame/header definitions from `fpsp.h` only indirectly; the algorithm itself is self-contained and uses plain 68040 integer instructions plus two documented errata `nop` workarounds.

## Integration Points
The main integration point is `bindec`, which uses `binstr` to serialize mantissa and exponent components into packed BCD strings. It is a utility routine rather than a standalone conversion pipeline.

## Risks
Packed-digit placement depends on the exact `d7` nibble-state protocol, so small edits can corrupt every second digit. The algorithm also assumes the input has already been normalized into the fractional format described in the comments.

## Test/Build Signals
- Built as part of the FPSP assembly set.
- No local tests exist; correctness is inferred from higher-level decimal conversion behavior.
- The explicit errata `nop` instructions are a build/runtime signal that the routine is tuned for 68040 hardware quirks.
