# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgcn_declspec_get.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn_declspec_get.cpp`
- Purpose: Checks `__declspec(property(get=...))` lowering on AMDGCN.
- Key points: `A::x` maps to static getter `_get_x`, `test()` loads `a.x` by calling `_ZN1A6_get_xEv`, and the temporary local still uses AS5 stack allocation and lifetime intrinsics. Study note: this is a property-access frontend lowering test, not an optimizer test.
