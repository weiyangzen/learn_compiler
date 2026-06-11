# Research: sources/llvm-project/clang/test/Sema/builtins-hvx-v62.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hvx-v62.c`
Purpose: HVX availability matrix at `hvxv62`, allowing v60 and v62 builtin calls while rejecting v65-only functionality. Dependencies/config: `+hvx-length128b` and `+hvxv62`. Study note: these HVX tests are narrow but ABI-relevant because the vector types and builtin enablement are tightly coupled.
