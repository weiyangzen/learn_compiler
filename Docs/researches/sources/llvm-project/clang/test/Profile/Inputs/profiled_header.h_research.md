# Research: sources/llvm-project/clang/test/Profile/Inputs/profiled_header.h

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/Inputs/profiled_header.h`
Purpose: tiny profiled header payload used by other profile tests to distinguish header-defined functions from main-file functions. Important symbol is `function_in_header(int)` with a single conditional. Integration role: included by `c-unprofiled.c` to prove profile data can exist only for header code. Risk/study note: intentionally minimal; any extra control flow would perturb counter layouts in dependent tests.
