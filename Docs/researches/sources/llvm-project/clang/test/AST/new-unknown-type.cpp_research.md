# Research: sources/llvm-project/clang/test/AST/new-unknown-type.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/new-unknown-type.cpp`
AST recovery test for `new Unknown` expressions when the allocated type is invalid. It checks that parsing/semantic recovery produces `RecoveryExpr` plus `UnresolvedLookupExpr` around `foo(...)` calls, while unrelated valid declarations like `b::Bar` and `bar` still build correctly; risk area is error recovery accidentally dropping later AST or crashing on malformed `new` nodes.
