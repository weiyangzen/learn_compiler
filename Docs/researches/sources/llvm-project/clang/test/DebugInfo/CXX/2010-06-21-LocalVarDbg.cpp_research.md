# Research: sources/llvm-project/clang/test/DebugInfo/CXX/2010-06-21-LocalVarDbg.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-06-21-LocalVarDbg.cpp`
Purpose: regression that local-variable metadata container names are not derived from invalid function names like destructors (`~A`). Key symbols are class `A::~A` and `foo`. Study note: it targets metadata naming hygiene, not user-visible type semantics.
