# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-literal.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-literal.cpp`
Purpose: verifies CodeView naming for literal-operator templates instantiated from UTF-8 string literals with non-ASCII code units. Key symbols are `operator""_x` and global `b = u8"... "_x`. Study note: the mangled template spelling must encode exact `char8_t` sequence values.
