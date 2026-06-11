# Research: sources/llvm-project/clang/test/CodeGen/weak-incomplete.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/weak-incomplete.c`
Minimal regression for weak references to incomplete types, checking only one `extern_weak` appears. Key symbols are forward-declared `struct S`, weak `foo1`, and function pointer `foo2`; integration role is symbol/linkage formation rather than executable semantics.
