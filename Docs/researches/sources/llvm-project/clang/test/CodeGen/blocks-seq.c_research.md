# Research: sources/llvm-project/clang/test/CodeGen/blocks-seq.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/blocks-seq.c`
Purpose: sequencing test for assignments to a captured `__block int`. `foo` performs `i = rhs();` and `i += rhs();`, and FileCheck ensures the RHS call happens before the forwarding-pointer lookup/load in each case. Integration role: guards evaluation order in byref assignment codegen. Risk/study note: similar in spirit to `block-byref-aggr.c`, but scalar and simpler.
