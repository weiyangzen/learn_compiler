# Research: sources/llvm-project/compiler-rt/lib/builtins/avr/mulhi3.S

## Purpose
Implements AVR signed/unsigned-compatible 16-bit integer multiplication helper `__mulhi3` for targets without a suitable hardware multiply sequence.

## Important APIs/Data Structures
Exports `__mulhi3` plus loop labels `__mulhi3_loop`, `__mulhi3_loop_a`, and `__mulhi3_end`. It consumes 16-bit operands in AVR ABI registers and returns the low 16-bit product in the designated result register pair.

## Control Flow
The function uses a shift-and-add multiplication loop: it inspects the multiplier bit, conditionally adds the multiplicand into the accumulating result, shifts operands, and repeats until all relevant bits are consumed. The final label returns after the product registers hold the result.

## Dependencies
No includes. The routine relies on AVR carry flag behavior across `lsr`, `ror`, `add`, `adc`, and branch instructions.

## Integration Points
Linked for AVR code generation when 16-bit multiplication cannot be emitted inline or is expected as a libgcc-compatible builtin symbol.

## Risks
Cycle count and register clobbers are part of the implicit ABI contract for small AVR systems. Since only the low half of the mathematical product is returned, tests must avoid assuming overflow detection.

## Test/Build Signals
Assembly should export only the intended helper symbol. Runtime checks should compare products across signed-looking and unsigned-looking bit patterns, because the low 16 bits are identical for two-complement multiplication.
