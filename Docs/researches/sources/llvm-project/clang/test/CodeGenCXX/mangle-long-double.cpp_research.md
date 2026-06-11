# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-long-double.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-long-double.cpp`
Purpose: single-purpose check that `long double` mangles as `g` on several Linux PowerPC/S390 targets. Only symbol is `void f(long double)`. Integration role: guards fundamental-type code selection across triples. Risk is low but ABI-visible if target classification changes.
