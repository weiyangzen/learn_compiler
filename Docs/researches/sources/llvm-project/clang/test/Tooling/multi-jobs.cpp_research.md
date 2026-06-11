# Research: sources/llvm-project/clang/test/Tooling/multi-jobs.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/multi-jobs.cpp`
Purpose: ensures repeated multi-job flags like `-no-integrated-as` are stripped consistently, not just overwritten by accident. The source forces a parse error after tool invocation. Integration role is robust compile-command sanitization.
