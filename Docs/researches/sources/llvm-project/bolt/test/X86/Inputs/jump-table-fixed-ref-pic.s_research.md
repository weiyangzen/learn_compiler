# Research: sources/llvm-project/bolt/test/X86/Inputs/jump-table-fixed-ref-pic.s

## Purpose
This fixture tests PIC-style jump-table handling when the code uses a fixed table entry reference instead of indexing by the runtime argument.

## Important APIs/Data Structures
The file defines `main` and a `.rodata` jump table `.Ljt_pic` with four 32-bit relative offsets to labels `.L1` through `.L4`.

## Control Flow
`main` bounds-checks `%rdi`, then only takes the jump-table path for argument value `1`. It loads the second table entry `.Ljt_pic+8(%rip)`, adds the table base, and jumps indirectly. Case labels set `%rax` to `1`, `0`, `2`, or default `3`, then return.

## Dependencies
The fixture depends on x86-64 RIP-relative addressing, signed 32-bit PIC table entries, and assembler support for label-difference expressions.

## Integration Points
BOLT must distinguish this fixed-reference indirect jump from a fully indexed jump table. The `.Ljt_pic` entries integrate code labels in `.text` with relative offsets stored in `.rodata`.

## Risks
Treating the fixed load as a dynamic indexed table can invent impossible outgoing edges. Conversely, failing to recognize the table reference can leave the indirect branch unresolved and reduce CFG quality.

## Test/Build Signals
Signals include successful assembly, BOLT recognition of the indirect jump target set, and preserved return values for the four case labels after rewriting.
