# Research: sources/llvm-project/clang/test/Parser/cxx-keyword-identifiers.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-keyword-identifiers.cpp`
- Purpose: verifies invalid use of keywords as parameter/member names and related recovery.
- Key items: `foo1`..`foo6`, local `int case`, `struct Foo::bar(*decltype(1) aux)`.
- Role / risks / notes: good study file for parser diagnostics on identifier classification and downstream recovery quality.
