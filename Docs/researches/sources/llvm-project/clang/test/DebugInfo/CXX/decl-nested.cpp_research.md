# Research: sources/llvm-project/clang/test/DebugInfo/CXX/decl-nested.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/decl-nested.cpp`
Purpose: verifies nested-class context does not break declaration/definition pairing for enclosing constructors, methods, and destructors. Key symbols are `OuterClass`, `InnerClass`, `OuterClass1::Bar`, `OuterClass2::~OuterClass2`, and their `DECL` subprograms. Study note: the inner static member forces type generation before the out-of-line definition.
