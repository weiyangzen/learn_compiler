# Research: sources/llvm-project/clang/test/CodeGenCXX/aix-static-init.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aix-static-init.cpp`
- Purpose: Baseline AIX static initialization/destruction test for ordinary globals, dynamic initialization from function calls, `constinit`, and local statics.
- Key points: `test1::t1/t2`, `test2::x = foo()`, `test3::constinit t`, and `test4::staticLocal` drive generation of `__cxx_global_var_init*`, `__dtor__*`, `__finalize__*`, guard variables, `_GLOBAL__sub_I__`, and `_GLOBAL__D_a`. Study note: `constinit` still gets destructor registration here because destruction, not initialization, is nontrivial.
