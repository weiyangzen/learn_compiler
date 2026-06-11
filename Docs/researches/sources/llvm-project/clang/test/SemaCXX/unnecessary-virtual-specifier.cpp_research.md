# Research: sources/llvm-project/clang/test/SemaCXX/unnecessary-virtual-specifier.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unnecessary-virtual-specifier.cpp`
- Purpose: checks `-Wunnecessary-virtual-specifier`, especially on `final` classes where new virtuals are redundant.
- Important symbols/config: `Foo final` and `Bar final : BarBase`, with destructor, assignment operators, overloads, and override combinations.
- Dependencies/integration: warning logic depends on class-finality, existing virtual-ness, and coexistence with `override` / missing-override diagnostics.
- Risks/study notes: the file deliberately does not warn on the common `virtual ... override` spelling for overrides, so warning suppression policy is part of the contract.
