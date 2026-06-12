# Research: sources/llvm-project/bolt/test/X86/Inputs/jump_table_reference.s

## Purpose
This fixture tests non-PIC absolute jump-table references. It gives BOLT a simple switch implemented through direct memory-indirect jumps using the global table `jt`.

## Important APIs/Data Structures
The only function is `main`. The important data structure is the global `.rodata` symbol `jt`, a table of `.quad` code labels `.L1`, `.L2`, and `.L3`. The control-transfer instructions `jmpq *jt+8` and `jmpq *jt(,%rdi,8)` are the key APIs from the optimizer's perspective.

## Control Flow
`main` first rejects indices greater than or equal to three and returns `3` through `.L4`. It has a special-case path for index one that jumps through `jt+8`; other accepted indices dispatch through the indexed jump table. Case blocks load `1`, `0`, or `2` into `%rax`, branch to `.L5`, and return.

## Dependencies
The file depends on ELF symbol resolution for an exported data symbol in `.rodata`, x86-64 absolute memory operands, and assembler support for function CFI. There are no library calls.

## Integration Points
BOLT integrates this with jump-table discovery, relocation handling for absolute table entries, and CFG reconstruction from indirect branches. The separate `jt+8` reference checks that BOLT can associate a fixed table-element reference with the same jump-table data used by the indexed dispatch.

## Risks
The fixed reference can be mistaken for unrelated data or a separate one-entry jump table. Reordering basic blocks without updating `.quad` relocations or direct table references would make the dispatch jump to stale addresses.

## Test/Build Signals
Signals are successful assembly, correct classification of `jt` as jump-table data, and rewritten disassembly where both the fixed and indexed indirect jumps still land on valid case labels.
