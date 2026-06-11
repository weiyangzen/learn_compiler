# Research: sources/llvm-project/clang/test/Templight/templight-nested-memoization.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-nested-memoization.cpp`
Purpose: nested-instantiation trace for recursive template `fib<N>` with memoization on repeated subproblems. `fib<4> x` checks recursive `TemplateInstantiation` and later `Memoization` entries for `fib<3>`, `fib<2>`, `fib<1>`, and `fib<0>`. Integration role is stress-testing nested event ordering.
