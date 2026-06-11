# Research: sources/llvm-project/clang/test/Sema/fn-ptr-as-fn-prototype.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/fn-ptr-as-fn-prototype.c`
AST-print regression test ensuring a typedefed function pointer does not accidentally scope a following anonymous enum inside a function declarator. Symbols are `typedef void (*g)()`, anonymous enum constant `k`, and `f`; `FileCheck` validates printed output ordering. Integration role is parser/Sema handoff timing for function declarators.
