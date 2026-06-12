# Research: sources/llvm-project/compiler-rt/lib/builtins/avr/mulqi3.S

## Purpose
Implements the AVR 8-bit multiplication helper `__mulqi3`, a compact shift-and-add routine used when byte multiplication is lowered to a runtime builtin.

## Important APIs/Data Structures
Exports `__mulqi3` with internal labels `__mulqi3_loop` and `__mulqi3_end`. Operand and result registers follow the AVR compiler runtime convention for QI-mode multiplication.

## Control Flow
The loop shifts through multiplier bits, conditionally accumulates the multiplicand, shifts for the next bit, and exits once the byte product has been formed. There is no sign-specific path because the low 8-bit product is the same modulo 256.

## Dependencies
No textual dependencies. It is tied to AVR flag behavior and byte-register operations.

## Integration Points
Used by AVR compiler-rt as the libgcc-compatible fallback for generated 8-bit multiply calls.

## Risks
Any register convention drift will break generated code. The routine returns a modular byte product, so callers needing a widened product must use a different helper.

## Test/Build Signals
Build by assembling the AVR builtin object and checking `__mulqi3` resolution. Runtime tests should cover zero, one, high-bit operands, and wraparound products.
