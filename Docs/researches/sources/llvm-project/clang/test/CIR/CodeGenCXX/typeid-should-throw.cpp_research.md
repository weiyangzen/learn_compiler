# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/typeid-should-throw.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/typeid-should-throw.cpp`
Purpose: tests when `typeid` on polymorphic glvalues must perform a null check and call `__cxa_bad_typeid`, versus cases where no check is required. Important symbols are the many `f1`–`f15` variants that cover conditional expressions, array subscripting, GNU `?:`, casts, and a constant-null rvalue-reference case; dependencies are polymorphic RTTI rules, CIR null comparison/control flow, and noreturn exception runtime entrypoint `__cxa_bad_typeid`. Integration role: captures semantic front-end decisions before RTTI lookup lowering; risk/study note: the negative tests (`f13`, `f14`) are as valuable as the positive ones because over-inserting null checks changes observable behavior.
