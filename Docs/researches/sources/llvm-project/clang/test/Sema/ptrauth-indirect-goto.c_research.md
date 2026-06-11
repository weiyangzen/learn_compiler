# Research: sources/llvm-project/clang/test/Sema/ptrauth-indirect-goto.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-indirect-goto.c`
Tests `-fptrauth-indirect-gotos` restrictions on label-address arithmetic. It rejects subtraction and addition involving `&&label` expressions before indirect `goto`. This protects codegen/security assumptions for authenticated indirect gotos.
