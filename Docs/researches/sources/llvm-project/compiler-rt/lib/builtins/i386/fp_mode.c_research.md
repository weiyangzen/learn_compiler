# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/fp_mode.c

## Purpose
Provides the 32-bit x86 runtime helper `__fe_getround/__fe_raise_inexact` for i386 floating environment helpers.

## Important APIs/Data Structures
Main ABI surface: `__fe_getround/__fe_raise_inexact`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation reads x87 control word and raises inexact through x87 division.

## Control Flow
Control flow is hand-written assembly: maps x87 rounding bits to `CRT_FE_*` and assumes x87/SSE modes agree. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../fp_mode.h` and uses inline x87 assembly.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
