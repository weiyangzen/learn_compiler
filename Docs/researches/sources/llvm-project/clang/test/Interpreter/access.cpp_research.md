# Research: sources/llvm-project/clang/test/Interpreter/access.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/access.cpp`
Purpose: REPL access-control regression test. Important symbols: class `B` with private alias `u` and private static `p`, out-of-class definitions `B::u* foo()` and `B::u * B::foo()`. Integration: checks interpreter diagnostics match normal C++ access rules, including the qualified-member-definition exception. Risk/study: good example of parser name lookup differing between free and member definitions.
