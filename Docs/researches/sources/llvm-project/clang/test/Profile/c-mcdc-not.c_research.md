# Research: sources/llvm-project/clang/test/Profile/c-mcdc-not.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-mcdc-not.c`
Purpose: tests MC/DC with logical negation, nested disjunction/conjunction, and a second function `internot` stressing branch-index encoding through many `!` operators. Important symbols are `@__profbm_test`, `@__profc_test`, `@__profbm_internot`, and repeated `xor i1` checks for `!` lowering. Integration role: guards correctness of MC/DC on normalized boolean trees, including inversion. Risk/study note: `internot` is effectively a white-box spec for the encoded transition table.
