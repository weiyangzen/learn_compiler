# Research: sources/llvm-project/clang/test/CIR/CodeGen/goto.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/goto.cpp`
- Purpose: exercises CIR CFG construction for `goto`, labels, labels inside `switch`, multiple labels/gotos in a row, and self-loop labels.
- Important symbols: `shouldNotGenBranchRet`, `shouldGenBranch`, `severalLabelsInARow`, `severalGotosInARow`, `multiple_non_case`, `case_follow_label`, `default_follow_label`, `g3`.
- Dependencies/integration: relies on CIR ops `cir.goto`, `cir.label`, `cir.br`, `cir.switch`, `cir.case`, `cir.break`; compares structure to LLVM/OGCG blocks.
- Risks/study notes: a control-flow normalization test more than a semantic one. Several checks are about avoiding unnecessary branches or preserving reachable label placement.
