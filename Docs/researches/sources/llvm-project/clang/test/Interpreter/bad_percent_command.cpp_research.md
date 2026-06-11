# Research: sources/llvm-project/clang/test/Interpreter/bad_percent_command.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/bad_percent_command.cpp`
Purpose: command parser negative test for unknown REPL `%` commands. Important config: `%foobar` should diagnose and `%quit` should terminate. Integration: validates REPL command UX rather than C++ semantics. Risk/study: brittle only to command wording.
