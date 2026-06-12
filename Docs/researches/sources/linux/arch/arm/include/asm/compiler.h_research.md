# Research: sources/linux/arch/arm/include/asm/compiler.h

## Purpose
Defines an assembly-time register-equivalence assertion macro used to verify compiler register allocation against inline-assembly expectations.

## Important APIs/data structures
- `__asmeq(x, y)`: emits `.ifnc` comparisons and `.err` on mismatch, with special handling for `r11/fp` and `r12/ip` alias names.

## Control flow
No runtime control flow exists. The macro expands into assembler conditional directives that stop compilation if the requested and actual register names are not equivalent.

## Dependencies
Depends only on assembler support for `.ifnc` and `.err`.

## Integration points
Used in ARM inline assembly sequences that need hard guarantees about which symbolic register name the compiler selected.

## Risks
The macro itself is small but critical for catching compiler/aliasing mismatches at build time. If it were wrong, inline assembly could silently bind to the wrong register naming convention.

## Test/build signals
The signal is compile-time failure when a register mismatch occurs; success means the inline assembly assumptions held.
