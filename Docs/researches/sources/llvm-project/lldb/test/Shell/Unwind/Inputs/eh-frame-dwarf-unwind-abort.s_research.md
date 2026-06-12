# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/eh-frame-dwarf-unwind-abort.s

## Purpose
Assembly fixture for unwind behavior around a hard-abort style function with DWARF CFI.

## Important APIs/Data Structures
Defines `asm_main`, `abort_function`, and global `g_hard_abort` labels/symbols with frame directives.

## Control Flow
The parent test enters the assembly path and validates how LLDB handles unwinding when execution reaches or models an aborting function.

## Dependencies
Depends on assembler CFI support and parent code that links/calls `asm_main`.

## Integration Points
Feeds LLDB unwind tests for edge cases where control flow does not return normally.

## Risks
Abort-style control flow can confuse return-address discovery and frame termination decisions.

## Test/Build Signals
No local RUN lines; parent tests observe unwind output.
