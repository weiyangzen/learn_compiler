# Research: sources/llvm-project/clang/test/CodeGenCXX/optnone-class-members.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-class-members.cpp`
Purpose: extends `optnone` coverage to member functions, static methods, declarations vs out-of-line definitions, and virtual overrides. Important symbols: classes `A`, `B`, `C`, methods with `__forceinline`, `always_inline`, `noinline`, `minsize`, and virtual override variants; checks compare `[[OPTNONE]]` vs `[[NORMAL]]`. Dependencies/integration: Itanium ABI triple, MS extensions, `-O2 -disable-llvm-passes`. Risks/study notes: shows that `optnone` is attached per definition, not inherited blindly across overrides.
