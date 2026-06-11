# Research: sources/llvm-project/clang/test/SemaCXX/cxx-member-pointer-op.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx-member-pointer-op.cpp`
Purpose: verifies semantic checks for `->*` and `.*` with member-function-pointer types. Key symbols are `pmfc` (`void (C::*)()`), static member pointer `C::a`, and bad expressions like `c->*pmfc()`. Dependencies are core member-pointer semantics and parse disambiguation between “call returning member pointer” vs “member pointer operand”. Integration role: guards the expression checker so it rejects applying `->*` / `.*` to a function result rather than a member-pointer object, while still accepting `x->*C::a` for data members. Risk/study note: this is narrowly semantic, but failures here can surface as parser-looking errors because the syntax is deceptively valid.
