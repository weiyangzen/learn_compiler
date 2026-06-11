# Research: sources/llvm-project/clang/test/AST/static-compound-literals-crash.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/static-compound-literals-crash.cpp`
Known-crash reproducer for C++20 static compound literals during codegen. Both namespaces exercise constant/static initialization paths involving compound literal arrays and self-referential evaluation; `not --crash` plus `expected-no-diagnostics` marks this as a bug tracker test, with the main study note being the FIXME that semantic acceptance still leads to backend failure.
