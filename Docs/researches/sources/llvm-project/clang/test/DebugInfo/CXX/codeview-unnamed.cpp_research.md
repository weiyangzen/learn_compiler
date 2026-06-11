# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-unnamed.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-unnamed.cpp`
Purpose: contrasts DWARF vs CodeView naming/identifiers for unnamed local structs, lambdas, and named local structs. Key symbols are locals `one`, `two`, `three`, `four` inside `main`. Study note: Windows needs synthetic identifiers for forward-reference matching; DWARF does not.
