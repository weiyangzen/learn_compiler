# Research: sources/llvm-project/clang/test/CodeGen/volatile.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/volatile.cpp`
C++ volatile-cast regression ensuring `const_cast`/`static_cast` to volatile references on scalars, aggregates, and `_Complex float` generate volatile IR accesses even under `-O2`. Important symbols are `agg`, `cf`, `vt`, `vol`; integration role is C++ expression classification plus volatile store/load formation, with the last unchecked `vt = const_cast<int&>(vol)` line serving as a likely study point for non-volatile access through casted reference.
