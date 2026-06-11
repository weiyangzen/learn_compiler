# Research: sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only.cpp`
Purpose: opposite-side regression that `line-tables-only`/`line-directives-only` modes do not emit type/variable/friend/inheritance debug records. Key symbols are namespace `NS`, classes `C/D/E/F`, globals `c/d/e/f`. Study note: absence of rich DI is the assertion.
