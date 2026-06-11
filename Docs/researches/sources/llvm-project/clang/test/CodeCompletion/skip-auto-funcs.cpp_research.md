# Research: sources/llvm-project/clang/test/CodeCompletion/skip-auto-funcs.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/skip-auto-funcs.cpp`
Purpose: tests which function bodies are skipped during completion-mode parsing, using warnings as observability. Important configurations are `-std=c++14`, multiple `auto`/`decltype(auto)` return forms, and `CHECK`/`CHECK-NOT` lines on assignment-in-condition warnings; integration role is parser behavior under code completion; risk is body-skipping heuristics changing diagnostics or completion visibility.
