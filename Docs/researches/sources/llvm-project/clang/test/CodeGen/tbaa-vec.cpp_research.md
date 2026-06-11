# Research: sources/llvm-project/clang/test/CodeGen/tbaa-vec.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-vec.cpp`
Purpose: confirms vector-typed members are treated as may-alias and therefore use omnipotent-char TBAA. In `foo`, stores to `A::a`/`A::b` should not get a more precise vector-field tag. Risk is over-precise alias metadata for vector objects.
