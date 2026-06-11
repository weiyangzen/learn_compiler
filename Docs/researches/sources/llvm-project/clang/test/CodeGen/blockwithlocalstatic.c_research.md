# Research: sources/llvm-project/clang/test/CodeGen/blockwithlocalstatic.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/blockwithlocalstatic.c`
Purpose: checks naming/emission of function-local statics declared inside blocks. `block`, `block1`, and `block2` each define a local static `test`, and FileCheck ensures distinct internal globals such as `@block_block_invoke.test`. Integration role: avoids symbol-collision or scoping bugs for block-local statics. Risk/study note: numbering of invoke functions is part of the observable naming convention.
