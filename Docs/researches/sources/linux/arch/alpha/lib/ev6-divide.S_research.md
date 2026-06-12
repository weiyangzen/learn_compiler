# Research: sources/linux/arch/alpha/lib/ev6-divide.S

## Purpose
Implements EV6-optimized software division/remainder helpers for Alpha compiler runtime support.

## Important APIs/Data Structures
- Exported macro-selected entry points `ufunction` and `sfunction`, resolved to the standard Alpha divide/mod helper names.
- Same macro switches as the generic version: `DIV`, `REM`, and `INTSIZE`.

## Control Flow
The file preserves the generic bit-at-a-time division algorithm but reschedules operations for EV6 issue rules. The unsigned path shifts the divisor until it brackets the dividend, then walks mask/divisor downward while conditionally subtracting and recording quotient bits. The signed path wraps the unsigned helper with absolute-value conversion and sign restoration.

## Dependencies
- Linux export support.
- Kbuild assembler flags from the Alpha lib Makefile.
- EV6 scheduling assumptions.

## Integration Points
- Replaces the generic `divide.S` generated helpers when EV6 is selected.
- Consumed implicitly by compiler-emitted divide/mod helper calls.

## Risks
- Macro-driven multi-variant assembly remains difficult to audit.
- Any divergence from the generic arithmetic semantics would affect compiler-generated code system-wide.
- EV6-specific rescheduling makes maintenance more specialized.

## Test/Build Signals
- Build emits the expected division-helper symbols from this source under EV6 configs.
- Runtime validation is correct signed and unsigned divide/mod behavior across 32-bit and 64-bit cases.
