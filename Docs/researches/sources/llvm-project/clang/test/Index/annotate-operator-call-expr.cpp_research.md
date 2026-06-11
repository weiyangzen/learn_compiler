# Research: sources/llvm-project/clang/test/Index/annotate-operator-call-expr.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-operator-call-expr.cpp`
Token annotation regression for overloaded `operator()` and `operator[]`, ensuring the punctuation tokens `(` `)` `[` `]` are annotated as references to the operator declarations in nested expressions. Risk is wrong ref-range attribution when operators nest.
