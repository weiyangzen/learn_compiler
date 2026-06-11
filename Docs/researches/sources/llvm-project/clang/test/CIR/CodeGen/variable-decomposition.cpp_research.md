# Research: sources/llvm-project/clang/test/CIR/CodeGen/variable-decomposition.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/variable-decomposition.cpp`
Purpose: checks structured binding lowering for a simple aggregate temporary.

Important symbols/configuration: `some_struct { int a; float b; }` and `function()` with `auto [a, b] = some_struct{1, 2.f};`. CIR materializes a private constant record, copies it into a stack slot, extracts members via `cir.get_member`, casts `int` to `float`, adds, and returns.

Dependencies/integration: LLVM/OGCG both lower the temporary aggregate materialization to `llvm.memcpy` from a private constant. The test shows CIR currently models structured bindings through normal aggregate storage and member loads, not a special decomposition IR node.

Risks/study notes: useful for seeing how decomposition declarations disappear into ordinary aggregate operations. It is also a clean example of constant aggregate materialization plus mixed-type arithmetic.
