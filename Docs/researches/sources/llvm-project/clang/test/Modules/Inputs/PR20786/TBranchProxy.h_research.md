# Research: sources/llvm-project/clang/test/Modules/Inputs/PR20786/TBranchProxy.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/TBranchProxy.h`
Includes `random.h` and `TFormula.h`; top of an include cycle/reuse regression chain. No local symbols. Risk/study: the include graph is the point.
