# Research: sources/llvm-project/clang/test/Index/comment-redeclarations.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/comment-redeclarations.cpp`
Redeclaration-comment inheritance test where only the second forward declaration of `Foo` is documented, but the first declaration and final definition should still surface the same comment. Risk area is comment association across redeclaration chains.
