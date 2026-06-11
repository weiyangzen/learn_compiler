# Research: sources/llvm-project/clang/test/Templight/templight-empty-entries-fix.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-empty-entries-fix.cpp`
Purpose: regression suite against empty/poorly named Templight trace entries. It covers lambdas, unnamed template parameters, default template/function arguments, unnamed structs, and template-template parameters via functions `a`, `d`, `foo`, and helper `b`/`C`. Risks/study: the file is about event naming quality and point-of-instantiation locations in complex/anonymous cases.
