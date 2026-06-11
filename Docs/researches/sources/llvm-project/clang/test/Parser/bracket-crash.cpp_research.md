# Research: sources/llvm-project/clang/test/Parser/bracket-crash.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/bracket-crash.cpp`
Purpose: crash regression for malformed `decltype` and anonymous-struct syntax, ending with an unterminated `decltype(`. The goal is error recovery without crashes at end-of-file. Integration role is parser resilience on broken bracketed constructs.
