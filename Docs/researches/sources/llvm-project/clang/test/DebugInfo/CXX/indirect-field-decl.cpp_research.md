# Research: sources/llvm-project/clang/test/DebugInfo/CXX/indirect-field-decl.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/indirect-field-decl.cpp`
Purpose: regression for indirect-field debug metadata produced by anonymous unions and their member-pointer use in templates. Key symbols are `Bar`, anonymous union member `i2`, and `Foo<Bar, &Bar::i2>`. Study note: indirect-field layout and union member metadata are the interesting pieces.
