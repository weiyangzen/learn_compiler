# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/chkstk2.S

## Purpose
Provides the 32-bit x86 runtime helper `_alloca and __chkstk` for Windows i386 stack probing that also decrements ESP.

## Important APIs/Data Structures
Main ABI surface: `_alloca and __chkstk`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation supports `_alloca`/old GCC `___chkstk` decorated entry points.

## Control Flow
Control flow is hand-written assembly: loops over 4 KiB pages, adjusts ESP by EAX, and preserves non-ESP registers. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../assembly.h` and is guarded for `__i386__`.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
