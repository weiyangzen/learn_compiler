# Research: sources/llvm-project/clang/test/SemaCXX/declspec-selectany.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/declspec-selectany.cpp`
- Purpose: tests `__declspec(selectany)` restrictions and declaration-order behavior.
- Important symbols: internal-linkage rejection on `test1`, late attribute warning on `test2`, normal usage on `test3`, and `constexpr` static data member `Test4::sdm`.
- Dependencies/configuration: Windows MSVC and PS4 triples with `-fdeclspec`, across C++14/C++17.
- Integration role: storage/linkage attribute validation relevant to COMDAT-style merging semantics.
- Risks/study notes: linkage is the main rule; the `constexpr` static member case matters for inline-definition style.
