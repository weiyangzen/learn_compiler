# Research: sources/llvm-project/clang/test/DebugInfo/CXX/alias.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/alias.cpp`
Purpose: verifies debug names and source locations for template aliases and regular `using` aliases, including line-directive-influenced names and spacing in template spellings. Key symbols are `x::bar`, `narf`, `tv`, `v`, and globals `bi/bf/bz/n/tvp/vp`. Study note: alias naming fidelity, not codegen, is the target.
