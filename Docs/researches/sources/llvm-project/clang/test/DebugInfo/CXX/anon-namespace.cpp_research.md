# Research: sources/llvm-project/clang/test/DebugInfo/CXX/anon-namespace.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/anon-namespace.cpp`
Purpose: checks optional emission of `DIImportedEntity` for anonymous namespaces when `-dwarf-explicit-import` is enabled. Key symbols are anonymous-namespace globals `a`, `a1`, `a2`, and pointers `b/b1/b2`. Study note: namespace import metadata, not variable contents, is what matters.
