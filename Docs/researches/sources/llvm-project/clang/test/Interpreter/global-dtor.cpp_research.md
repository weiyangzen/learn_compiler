# Research: sources/llvm-project/clang/test/Interpreter/global-dtor.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/global-dtor.cpp`
Purpose: checks a global object’s destructor runs at REPL shutdown on supported platforms. Important symbol: global `D d` with logging destructor. Integration: validates finalization/lifetime cleanup in the interpreter. Risk/study: relies on GNU exception/runtime support.
