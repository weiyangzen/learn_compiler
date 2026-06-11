# Research: sources/llvm-project/clang/test/CoverageMapping/consteval.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/consteval.cpp`
- Purpose: Ensures `consteval` functions do not get coverage mappings because they generate no runtime code.
- Important symbols/config: `g()`, `S::s()`, `main()` calls both in evaluated constant contexts.
- Dependencies/integration/risk: Prevents misleading or dangling coverage metadata for compile-time-only functions.
