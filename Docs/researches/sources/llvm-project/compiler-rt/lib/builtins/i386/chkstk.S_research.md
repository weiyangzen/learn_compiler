# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/chkstk.S

## Purpose
Provides the 32-bit x86 runtime helper `__chkstk_ms` for MinGW/GCC stack probing without changing ESP.

## Important APIs/Data Structures
Main ABI surface: `__chkstk_ms`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation probes guard pages for a requested stack allocation size in EAX.

## Control Flow
Control flow is hand-written assembly: loops over 4 KiB pages and returns with ESP unchanged. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../assembly.h` and is guarded for `__i386__`.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
