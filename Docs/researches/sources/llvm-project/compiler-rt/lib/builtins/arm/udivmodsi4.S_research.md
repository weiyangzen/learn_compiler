# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/udivmodsi4.S

## Purpose
Implements ARM unsigned 32-bit integer division and remainder runtime support.

## Important APIs/Data Structures
Exports/aliases `__udivmodsi4`. Calls to sibling helpers observed here are none declared in this file; notable local labels include `div0block`, `divby0`, `divby1`, `quotient0`.

## Control Flow
When ARM integer divide instructions are available, the fast path checks divisor zero and uses `sdiv`/`udiv` plus `mls` for remainders. Otherwise the code uses absolute-value wrappers for signed operations and binary long division for unsigned quotient/remainder, with CLZ-assisted dispatch where available.

## Dependencies
Includes `../assembly.h`. It depends on `assembly.h`, ARM architecture feature macros, and sibling unsigned division/modulo routines named in the branch/call sites.

## Integration Points
These functions satisfy compiler-generated calls for 32-bit division and AEABI names on ARM targets lacking inline hardware support.

## Risks
Risks include divide-by-zero convention drift, `INT_MIN / -1` behavior matching the expected runtime contract, CLZ availability in Thumb modes, and quotient/remainder sign correction.

## Test/Build Signals
Build signals are assembly across hardware-IDIV and software-division configurations. Runtime tests should cover zero divisors, one divisors, numerator smaller than denominator, signed negative combinations, and high-bit unsigned operands.

## Source Notes
This report is based on the listed file only. The file has 179 source lines. Exported or macro-level symbols detected here: `__udivmodsi4`. Includes detected here: `../assembly.h`.
