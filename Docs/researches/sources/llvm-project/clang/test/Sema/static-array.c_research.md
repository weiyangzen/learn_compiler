# Research: sources/llvm-project/clang/test/Sema/static-array.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/static-array.c`
Semantic tests for C array parameters with `static` and qualifiers in declarators. It checks non-null/size warnings at call sites, illegal uses outside function prototypes or in non-outermost array derivations, and odd interactions with blocks/functions. Integration role is parameter contract diagnostics and declarator legality.
