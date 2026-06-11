# Research: sources/llvm-project/clang/test/Index/USR/structural-value-tpl-arg.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/USR/structural-value-tpl-arg.cpp`
C++20 USR test for structural non-type template arguments: floating-point `Tpl<1.5>`/`Tpl<1.7>` and pointer-valued `Tpl<&s.n>` vs `Tpl<(void*)&s.n>`. It verifies stable hashing/identity for structural NTTP values in specialization USRs.
