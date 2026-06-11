# Research: sources/llvm-project/clang/test/CodeGen/volatile-2.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/volatile-2.c`
Small Darwin/x86_64 test for volatile `_Complex float` conversion and self-assignment. It depends only on Clang complex lowering and FileCheck; its role is verifying paired volatile real/imag loads and stores, with risk that alignment or aggregate lowering changes could invalidate exact instruction order.
