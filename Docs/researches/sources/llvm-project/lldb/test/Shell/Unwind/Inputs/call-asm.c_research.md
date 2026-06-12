# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/call-asm.c

## Purpose
C wrapper fixture that calls an assembly-defined `asm_main` for unwind tests.

## Important APIs/Data Structures
Declares `int asm_main() __asm("asm_main")` and defines `main` returning `asm_main()`.

## Control Flow
The parent test links this C wrapper with one of the assembly unwind fixtures so the process has a normal C entry point that transfers into custom assembly.

## Dependencies
Depends on a companion object defining `asm_main` and compiler support for the `__asm` symbol-name attribute.

## Integration Points
Bridges LLDB process launch and custom assembly unwind scenarios.

## Risks
If the assembly symbol name changes or the attribute is unsupported, linking fails. The wrapper intentionally has no other behavior.

## Test/Build Signals
No local RUN lines; parent tests validate execution and unwinding through the linked assembly.
