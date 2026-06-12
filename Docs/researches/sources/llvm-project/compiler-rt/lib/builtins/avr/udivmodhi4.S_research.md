# Research: sources/llvm-project/compiler-rt/lib/builtins/avr/udivmodhi4.S

## Purpose
Provides the AVR signed 16-bit divide-and-remainder runtime helper used when generated code needs `__divmodhi4` instead of inlining division. It follows the avr-gcc exception ABI where quotient and remainder are returned in register pairs.

## Important APIs/Data Structures
Exports `__divmodhi4`; labels `__divmodhi4_a`, `__divmodhi4_b`, `__divmodhi4_c`, and `__divmodhi4_exit` are local control targets. The quotient is returned through `R23:R22`, the remainder through `R25:R24`, and the implementation uses `__tmp_reg__`, `R21`, `R26:R27`, and SREG bit `T` as scratch state.

## Control Flow
The routine records the dividend sign with `bst`, conditionally two-complements the dividend and divisor, calls `__udivmodhi4` for unsigned arithmetic, then restores quotient and remainder signs with short helper labels before returning. The unsigned helper does the numeric division; this file is mostly sign normalization and ABI return repair.

## Dependencies
No textual includes. It depends on the separately linked AVR builtin `__udivmodhi4` and on AVR instruction semantics for `bst`, `brtc`, `sbrc`, `com`, `neg`, `sbci`, `rcall`, and `ret`.

## Integration Points
Selected by compiler-rt builtins for AVR targets that need signed 16-bit division with both quotient and remainder. It must be assembled with the rest of the AVR builtin objects so the `__udivmodhi4` call resolves.

## Risks
Register allocation and SREG `T` usage are ABI-sensitive; changing scratch registers can corrupt caller-visible state. Signed minimum divided by `-1` follows low-level two-complement behavior rather than adding high-level overflow checks.

## Test/Build Signals
Build signals are AVR assembly success and symbol export for `__divmodhi4`. Runtime tests should compare quotient and remainder for positive/negative operand combinations and zero/nonzero remainder cases against compiler expectations.
