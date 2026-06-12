# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/windows-unaligned-x86_64-asm.s

## Purpose
Windows x86_64 assembly companion for unaligned stack or call-frame unwind tests.

## Important APIs/Data Structures
Defines SEH-protected `call_func` and `realign_stack` with `.seh_proc`, `.seh_stackalloc`, and `.seh_endprologue` directives.

## Control Flow
`call_func` allocates shadow space and calls `realign_stack`; `realign_stack` moves arguments and calls a function pointer, then restores the stack. Parent tests link it with the C++ file.

## Dependencies
Depends on Windows x86_64 assembler SEH directives and a companion C++ caller.

## Integration Points
Feeds LLDB Windows unwind tests involving SEH unwind metadata, stack realignment, and indirect calls.

## Risks
SEH prologue annotations must match the actual stack adjustments. Mismatches can produce invalid unwind plans.

## Test/Build Signals
No local RUN lines; parent tests validate unwinding through the assembly helpers.
