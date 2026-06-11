# Research: sources/llvm-project/clang/test/CIR/CodeGen/try-no-throwing-calls.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/try-no-throwing-calls.cpp`
Purpose: regression test for `TryOp` flattening when a `try` block contains catch handlers but no potentially throwing calls.

Important symbols/configuration: `nonThrowing() noexcept` and `test()`. The checked property is that the try-body `cir.call` and store remain in CIR/LLVM output instead of being dropped just because no unwind edge exists.

Dependencies/integration: targets the CIR flattening/lowering path rather than EH runtime behavior. The LLVM and OGCG sides both reduce to a normal `call` + `store`, confirming that EH scaffolding is optimized away without corrupting the original side effects.

Risks/study notes: the failure mode described is a crash when handler regions reference values from an inlined try body. This file is useful when studying CIR canonicalization around “degenerate EH”: syntax says `try`, CFG says plain straight-line code.
