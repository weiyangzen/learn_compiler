# Research: sources/llvm-project/clang/test/SemaCXX/builtin-exception-spec.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-exception-spec.cpp`
Purpose: smoke test that including a system header and redeclaring `malloc` under `extern "C"` does not trigger exception-spec diagnostics. Integration role is compatibility regression around header interactions.
