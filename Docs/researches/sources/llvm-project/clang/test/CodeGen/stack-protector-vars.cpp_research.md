# Research: sources/llvm-project/clang/test/CodeGen/stack-protector-vars.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-protector-vars.cpp`
Purpose: tests per-variable `stack_protector_ignore` handling and the warning that `-fstack-protector-all` overrides it. `test1`–`test5` use large arrays and nontrivial `S` objects so CodeGen emits `!stack-protector !{i32 0}` metadata on selected allocas. Risk is inconsistent metadata placement across multiple allocas or missing override diagnostics.
