# Research: sources/llvm-project/bolt/test/X86/Inputs/jump-table-pic.s

## Purpose
This assembly fixture tests a PIC-style jump table where the register holding the table base is defined outside the basic block containing the indirect jump.

## Important APIs/Data Structures
The file defines `main`, labels `.L12`, `.L5`, `.L6`, `.L2`, `.LUNREACHABLE`, and `.LJUMPTABLE`. The table stores 32-bit relative offsets from `.LJUMPTABLE` to the destination labels.

## Control Flow
`main` saves `%rbx`, loads the jump-table base into `%rcx`, bounds-checks `%edi`, indexes the table, adds the base to produce an absolute target, and jumps. Cases add `9`, `8`, or `2` to `%rdi`, or branch to a label placed at the function end to model unreachable code. All normal cases return through `.L12`.

## Dependencies
The source depends on x86-64 PIC addressing, `.cfi_remember_state` and `.cfi_restore_state`, and assembler label-difference expressions in `.rodata`.

## Integration Points
BOLT must track the table base definition across basic blocks and recognize the table entries as code references. The end-of-function target tests integration between jump-table recovery and function boundary handling.

## Risks
If dataflow for `%rcx` is local-only, BOLT may miss the table. The `.LUNREACHABLE` entry can look like a target past normal code, so a boundary mistake could either extend the function incorrectly or drop a valid table entry.

## Test/Build Signals
Signals are successful assembly, recovered jump-table targets including the unreachable-style label, and preserved CFI state around the shared return block.
