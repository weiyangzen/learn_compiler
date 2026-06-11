# Research: sources/llvm-project/clang/test/PCH/pragma-pointers_to_members.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-pointers_to_members.cpp`
Purpose: verifies MSVC `#pragma pointers_to_members` affects pointer-to-member sizes consistently through PCH use. `S0`, `S1`, and `S2` are incomplete types used only in `static_assert(sizeof(int S::*) == ...)`, making layout policy the whole test. Integration role is target/MS extension ABI state serialization.
