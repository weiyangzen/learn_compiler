# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-valist.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-valist.cpp`
Purpose: cross-target test showing `va_list` mangles according to the target ABI’s underlying representation. `test1::test1` and `Test2::test2` are compiled for ARM AAPCS/APCS, MIPS, x86, and x86_64 and expect `St9__va_list`, `Pv`, `Pc`, or `P13__va_list_tag`. Integration role: ensures typedef lowering feeds the mangler correctly per target ABI. Risk: this is a good reminder that source spelling `va_list` is not ABI-stable.
