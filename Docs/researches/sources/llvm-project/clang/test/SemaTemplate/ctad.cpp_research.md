# Research: sources/llvm-project/clang/test/SemaTemplate/ctad.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ctad.cpp`
Purpose: C++17/C++20 class template argument deduction regression suite, especially access control, inherited constructors, alias/default interactions, and deduction-guide synthesis failures.

- Configuration: runs under C++17 and C++20 with `-Wno-c++20-extensions`.
- Important symbols: `A`, `D`, `Y`, `NoCrashOnGettingDefaultArgLoc::D`, `AsValueParameter::B`, alias-based deduction in `ConvertDeducedTemplateArgument`, and bug repros `GH69987`, `pr165560`, `GH167513`.
- Dependencies: CTAD machinery, deduction-guide generation, access checking, inherited constructors.
- Integration role: protects Clang’s guide synthesis and overload reporting, including error-note quality for implicit guides.
- Risks: many tests depend on exact diagnostic notes for implicit deduction guides; these are fragile but intentional.
- Study notes: the `Access` namespace shows deduction can fail because dependent nested types are inaccessible; `NoCrashOnGettingDefaultArgLoc` and `pr165560` are crash-oriented reductions.
