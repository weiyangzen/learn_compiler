# Research: sources/llvm-project/clang/test/Sema/scoped-atomic-ops.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/scoped-atomic-ops.c`
Semantic coverage for `__scoped_atomic_*` builtins across AMDGCN, x86_64, and SPIR/SPIR-V. It checks arity, valid memory scope enums, pointer/integer requirements, allowed operations on integer vs float types, compare-exchange/exchange forms, and return typing. Integration role is builtin signature validation plus scope-argument checking.
