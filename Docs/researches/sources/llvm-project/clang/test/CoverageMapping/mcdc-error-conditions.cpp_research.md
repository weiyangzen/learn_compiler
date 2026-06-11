# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-error-conditions.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-error-conditions.cpp`
- Purpose: Verifies diagnostics when MC/DC expressions exceed configured limits on conditions or test vectors.
- Important symbols/config: `func_conditions` with 7 conjuncts, `func_isR` with a huge disjunction/range expression; flags `-fmcdc-max-test-vectors` and `-fmcdc-max-conditions`.
- Dependencies/integration/risk: Diagnostic-policy test rather than mapping-content test. Study note: unsupported expressions still get ordinary branch coverage checks later in the file.
