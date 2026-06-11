# Research: sources/llvm-project/clang/test/CodeGenCXX/2006-11-30-ConstantExprCrash.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2006-11-30-ConstantExprCrash.cpp`
Crash test for taking addresses of a derived global through base pointers in static initialization. `sys_auto_is_null`, `getsys_variables`, and `sys_variables` exercise constant-expression handling with inheritance.
