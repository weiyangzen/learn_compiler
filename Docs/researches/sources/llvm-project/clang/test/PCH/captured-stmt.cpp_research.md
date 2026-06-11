# Research: sources/llvm-project/clang/test/PCH/captured-stmt.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/captured-stmt.cpp`
Purpose: verifies captured statements (`#pragma clang __debug captured`) survive PCH in both free and member functions. Important symbols are `foo(int&,int)`, `C::bar(int&)`, and the captured blocks that mutate references / `this->val`. Dependencies/integration: Clang internal captured-stmt AST nodes and member-context capture. Risk/study note: debug-only construct, but structurally similar to outlined capture forms used elsewhere.
