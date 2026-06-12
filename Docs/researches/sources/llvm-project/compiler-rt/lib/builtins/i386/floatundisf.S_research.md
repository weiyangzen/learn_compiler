# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/floatundisf.S

## Purpose
Provides the 32-bit x86 runtime helper `__floatundisf` for unsigned 64-bit integer to float conversion.

## Important APIs/Data Structures
Main ABI surface: `__floatundisf`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation branch-free conversion avoiding x87 in active implementation.

## Control Flow
Control flow is hand-written assembly: uses 2^52, sticky, and exponent-bias constants to round to single precision. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../assembly.h` and is guarded for `__i386__`.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
