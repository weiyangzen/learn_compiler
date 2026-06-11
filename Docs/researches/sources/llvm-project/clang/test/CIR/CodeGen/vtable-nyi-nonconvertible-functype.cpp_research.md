# Research: sources/llvm-project/clang/test/CIR/CodeGen/vtable-nyi-nonconvertible-functype.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-nyi-nonconvertible-functype.cpp`
Purpose: covers a currently tricky vtable-emission case where virtual function signatures involve incomplete, non-convertible types in return or parameter position.

Important symbols/configuration: incomplete `Ret1` and `Param2`; classes `S1` and `S2` with virtual `badReturn()` and `badParam(Param2)`. CIR still emits `_ZTV2S1` and `_ZTV2S2` with function entries pointing at those methods, and declares the methods with CIR record types `!rec_Ret1` / `!rec_Param2`. LLVM checks intentionally split between CIR-lowered LLVM (`LLVMCIR`) and OGCG.

Dependencies/integration role: this file verifies that CIR can keep vtable constants well-typed enough for emission even when OGCG falls back to opaque or less-typed declarations. It is an ABI-constant test plus a declaration-lowering test.

Risks: the filename marks this area as “NYI”; it is likely under active transition. The contrast between CIR’s typed private declarations and OGCG’s looser `declare void ...` forms shows that backend compatibility here is delicate.

Study notes: `S1::key()` and `S2::key()` exist only to force vtable emission. The interesting part is not call lowering, but that the vtable can legally name methods whose full lowered LLVM function types are awkward because the source types are incomplete.
