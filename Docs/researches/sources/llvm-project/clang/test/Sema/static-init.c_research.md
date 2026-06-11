# Research: sources/llvm-project/clang/test/Sema/static-init.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/static-init.c`
Tests what counts as a compile-time constant for static initialization. It rejects initializers based on another non-const static, certain pointer-to-integer casts in aggregate initializers, and accepts some self-address integer initializations. Integration role is C constant-expression rules for globals/statics.
