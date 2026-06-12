# Research: sources/llvm-project/compiler-rt/lib/builtins/avr/udivmodqi4.S

## Purpose
Implements the AVR signed 8-bit divide-and-remainder helper `__divmodqi4`, giving generated code a compact library routine for byte-sized signed division.

## Important APIs/Data Structures
Exports `__divmodqi4` and uses label `__divmodqi4_1` for the shared post-division sign path. The ABI returns quotient and remainder in AVR byte registers documented by the file comments, while SREG bit `T` records the input sign relationship.

## Control Flow
The function tests operand signs, negates signed inputs into unsigned magnitude form, calls `__udivmodqi4`, then conditionally negates the quotient and remainder before returning. The branch structure is intentionally short to reduce code size on AVR.

## Dependencies
No C headers or assembly includes. It depends on `__udivmodqi4` being linked and on AVR skip/branch instructions preserving the expected flags.

## Integration Points
Used by AVR code generation when an 8-bit signed division also needs a modulo result. It forms a signed wrapper around the unsigned byte division primitive.

## Risks
The helper is register-convention heavy; any mismatch with the compiler ABI will silently produce wrong quotient or remainder. Division by zero behavior is inherited from the unsigned helper and is not guarded here.

## Test/Build Signals
Assemble for AVR and check that `__divmodqi4` and `__udivmodqi4` resolve. Runtime tests should cover all sign combinations, small magnitudes, `-128` edge cases, and remainders with dividend sign.
