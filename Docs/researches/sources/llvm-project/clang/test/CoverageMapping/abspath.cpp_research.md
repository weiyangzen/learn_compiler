# Research: sources/llvm-project/clang/test/CoverageMapping/abspath.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/abspath.cpp`
- Purpose: Verifies stored file paths in coverage mapping are normalized/absolute as expected.
- Important symbols/config: checks `@__llvm_coverage_mapping` payload under relative `Inputs/../abspath.cpp` and generated temp-path source.
- Dependencies/integration/risk: Tooling-facing test for path serialization. Risk is incorrect path canonicalization in coverage metadata.
