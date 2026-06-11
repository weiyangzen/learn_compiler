# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-out-of-line-def.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-out-of-line-def.cpp`
Very broad suite for out-of-line definitions of members, nested members, enums, and constrained methods in primary templates, constrained partial specializations, and nested classes. It also covers requires-expressions mentioning members, constrained member templates, SFINAE in constrained members, pack-index expressions in constraints, friend declarations, and many matching/non-matching out-of-line definitions from specific GH regressions. Integration-wise this is the main declaration-matching test for constrained out-of-line definitions; the visible `FIXME`s show remaining mismatches around pack-index expressions and constrained member templates.
