# Research: sources/llvm-project/clang/test/CodeGen/indirect-noundef.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/indirect-noundef.cpp`
Purpose: checks `noundef` analysis on direct and indirect calls in C++, including a union-return case that should not gain `noundef`. Symbols are union `u1`, globals `indirect_callee_int_ptr`/`indirect_callee_union_ptr`, functions `indirect_callee_int`, `indirect_callee_union`, and `main`. Dependencies are IR function type attributes, indirect-call lowering, and interaction with memory-sanitizer param/retval options. Integration role is precise ABI contract emission; risk is over-applying `noundef` to union-typed values.
