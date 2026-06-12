# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/floatdidf.S

## Purpose
Provides the 32-bit x86 runtime helper `__floatdidf` for signed 64-bit integer to double conversion.

## Important APIs/Data Structures
Main ABI surface: `__floatdidf`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation uses x87/PIC constants to form a double result.

## Control Flow
Control flow is hand-written assembly: splits high/low words and uses 2^32/2^52 constants to avoid slow stalls. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../assembly.h` and is guarded for `__i386__`.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
