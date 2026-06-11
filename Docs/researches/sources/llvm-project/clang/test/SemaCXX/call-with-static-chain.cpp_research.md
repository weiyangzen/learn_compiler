# Research: sources/llvm-project/clang/test/SemaCXX/call-with-static-chain.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/call-with-static-chain.cpp`
Purpose: validates argument restrictions for `__builtin_call_with_static_chain`. Important symbols: free function `f`, member `A::f`, typedef `I`. Dependencies/config: verify test. Integration role: accepts a non-member call expression as the first operand and rejects member-call and pseudo-destructor forms. Risks/study notes: narrow parser/Sema coverage only.
