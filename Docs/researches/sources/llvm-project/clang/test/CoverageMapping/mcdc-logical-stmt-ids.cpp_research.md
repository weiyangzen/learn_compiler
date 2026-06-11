# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-stmt-ids.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-stmt-ids.cpp`
Purpose: regress MC/DC coverage mapping for nested `if` chains using pure `&&`, pure `||`, and mixed boolean forms. Key symbols are `func_if_and`, `func_if_or`, `func_if_mix` plus dense `CHECK` expectations for decision/branch IDs under `-fcoverage-mcdc -dump-coverage-mapping`; integration is with Clang’s coverage-mapping builder and short-circuit modeling. Risks/study: ID numbering and source ranges are brittle, especially where reused subexpressions and mixed operators affect counter threading.
