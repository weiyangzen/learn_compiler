# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/divsi3.S

## Purpose
Implements ARM signed 32-bit integer division runtime support.

## Important APIs/Data Structures
Exports/aliases `__aeabi_idiv`, `__divsi3`. Calls to sibling helpers observed here are `__udivsi3`; notable local labels include `divzero`.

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
This report is based on the listed file only. The file has 83 source lines. Exported or macro-level symbols detected here: `__aeabi_idiv`, `__divsi3`. Includes detected here: `../assembly.h`.
