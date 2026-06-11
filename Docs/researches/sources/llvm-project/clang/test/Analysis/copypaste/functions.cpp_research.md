# Research: sources/llvm-project/clang/test/Analysis/copypaste/functions.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/functions.cpp`
Basic positive/negative suite for function-body clone detection. `max`/`maxClone` are the canonical clone pair; the remaining functions show that different statement kinds, comparators, or variable-use patterns break equivalence. Study note: comments emphasize clone signatures must preserve statement-class data, not just tokens.
