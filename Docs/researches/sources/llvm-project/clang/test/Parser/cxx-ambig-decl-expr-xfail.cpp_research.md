# Research: sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr-xfail.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr-xfail.cpp`
Purpose: known-failing ambiguity test between declaration and expression parsing. `X (*x)(int(y), int(y)) = Y<int, float>(), ++y;` is intended to stress the parser’s disambiguation logic. Integration role is documenting an unresolved parser ambiguity (`XFAIL`).
