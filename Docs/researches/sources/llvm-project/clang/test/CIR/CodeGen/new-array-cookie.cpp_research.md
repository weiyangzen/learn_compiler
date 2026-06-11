# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-array-cookie.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-cookie.cpp`
- Purpose: verifies array-new cookie layout for non-trivially-destructible elements.
- Important symbols/configuration: `struct S` with destructor, `allocArray(int)`; CIR stores an element count cookie at the raw allocation address, then advances the data pointer by 8 bytes using byte-pointer arithmetic.
- Dependencies/integration: ABI-relevant array allocation lowering; checks raw allocator call `_Znam`, cookie store type, and exact pointer adjustment.
- Risks/study notes: the key bug class is scaling the cookie offset by pointer size or element size instead of treating it as a fixed byte count.
