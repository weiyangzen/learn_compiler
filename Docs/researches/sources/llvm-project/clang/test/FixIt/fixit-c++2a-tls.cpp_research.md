# Research: sources/llvm-project/clang/test/FixIt/fixit-c++2a-tls.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-c++2a-tls.cpp`
Tests `constinit` mismatch recovery for `thread_local` definitions in C++20 mode. The fix-it must add `constinit` to the initializing declaration so it matches the prior `extern thread_local constinit int a;`; the run applies edits and checks the rewritten source text. Risk: order of specifiers in the replacement string is part of the expected output.
