# Research: sources/llvm-project/clang/test/DebugInfo/CXX/dllimport-base-class.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/dllimport-base-class.cpp`
Purpose: ensures full debug definitions are emitted for classes imported from DLLs when needed as bases or method owners. Key symbols are `ImportedAfterCompletion`, `OutOfLineCtor`, `ImportedBase`, `DerivedFromImported`, `ImportedMethod`. Integration role: Windows import semantics should not force unusable forward-only DI for debugger member inspection.
