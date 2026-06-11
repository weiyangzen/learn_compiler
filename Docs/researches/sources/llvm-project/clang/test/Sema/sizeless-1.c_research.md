# Research: sources/llvm-project/clang/test/Sema/sizeless-1.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/sizeless-1.c`
Large AArch64 SVE sizeless-type semantics suite. It rejects non-local sizeless objects, `sizeof`/`alignof`, arrays/fields/atomics/alignment attributes, pointer arithmetic, scalar control-flow use, casts, overload mismatches, and many initializer forms, while allowing local variables, passing/returning, varargs, and `_Generic` matching where appropriate. This is a core contract file for sizeless SVE type restrictions.
