# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen_safelen.cpp

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen_safelen.cpp`
- Purpose: verifies combined `safelen(3) simdlen(2)` handling for IRBuilder-generated SIMD loops.
- Important symbols/config: same `simple` pattern as prior file, but FileCheck only requires `vectorize.enable` and `vectorize.width = 2`; there is no parallel-access metadata on the first loop body in the checked IR.
- Integration/risk/study notes: demonstrates precedence of emitted vector width from `simdlen`; study point is that `safelen` is not directly asserted here, so the test is narrower than the pragma surface suggests.
