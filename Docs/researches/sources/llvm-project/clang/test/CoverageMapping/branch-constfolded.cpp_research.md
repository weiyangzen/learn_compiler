# Research: sources/llvm-project/clang/test/CoverageMapping/branch-constfolded.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/branch-constfolded.cpp`
- Purpose: Ensures branch coverage and MC/DC handle constant-folded logical operands without inventing impossible regions.
- Important symbols/config: many `false &&`, `true ||`, mixed short-circuit cases, plus one `if (true && false)`.
- Dependencies/integration/risk: High-value semantics test for coverage precision. Study note: it distinguishes preserving decision structure from preserving all runtime branchability.
