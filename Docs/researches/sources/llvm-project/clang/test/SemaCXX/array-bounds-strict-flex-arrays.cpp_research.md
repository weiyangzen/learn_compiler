# Research: sources/llvm-project/clang/test/SemaCXX/array-bounds-strict-flex-arrays.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/array-bounds-strict-flex-arrays.cpp`
Purpose: shows how `-fstrict-flex-arrays` levels 1/2/3 reinterpret trailing arrays `[10]`, `[1]`, and `[0]` for bounds warnings. `t`, `t0`, `t1`, and `t2` encode the policy matrix. Integration role is warning behavior controlled by a frontend flag; risk is changing which legacy idioms are treated as flexible arrays.
