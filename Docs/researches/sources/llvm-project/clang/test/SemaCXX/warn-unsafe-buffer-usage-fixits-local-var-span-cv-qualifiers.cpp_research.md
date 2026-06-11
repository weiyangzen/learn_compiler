# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-local-var-span-cv-qualifiers.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-local-var-span-cv-qualifiers.cpp`
Purpose: checks conversion of local pointer variables to `std::span` while preserving cv-qualification of the pointee and ignoring top-level pointer qualifiers. Covered forms include `const`, `volatile`, combined qualifiers, typedef-blocked cases, and `decltype`-based pointee spelling. Integration role is type-text reconstruction for declaration fix-its. Study note: typedefs that alias the pointer type itself are intentionally not rewritten because the fixer cannot safely re-express them.
