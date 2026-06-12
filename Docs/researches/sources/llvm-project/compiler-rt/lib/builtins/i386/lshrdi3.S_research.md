# Research: sources/llvm-project/compiler-rt/lib/builtins/i386/lshrdi3.S

## Purpose
Provides the 32-bit x86 runtime helper `__lshrdi3` for 64-bit logical right shift.

## Important APIs/Data Structures
Main ABI surface: `__lshrdi3`. It follows the i386 compiler-rt calling convention, using EAX/EDX and stack-passed operands as appropriate. The operation zero-fills while shifting a 64-bit integer right.

## Control Flow
Control flow is hand-written assembly: SSE2 path uses XMM shifts; fallback uses GPR shifts and zero high-word handling. It ends with compiler-rt function end/no-exec-stack directives where applicable.

## Dependencies
Includes `../assembly.h` and is guarded for `__i386__`.

## Integration Points
Selected for 32-bit x86 compiler-rt builds as target-specific replacements for generic C libcalls. Compiler-generated operations call these symbols directly when the hardware/ABI lacks a native single instruction sequence.

## Risks
Risks are register preservation mistakes, stack-layout assumptions, PIC constant addressing, divide-by-zero behavior matching hardware, and divergence from generic C semantics for boundary values.

## Test/Build Signals
Build signal is assembler success under i386 configurations, including PIC where relevant. Tests should execute the helper against native C reference behavior over boundary operands, random operands, and target-specific calling convention checks.
