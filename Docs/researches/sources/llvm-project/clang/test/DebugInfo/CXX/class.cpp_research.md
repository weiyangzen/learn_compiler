# Research: sources/llvm-project/clang/test/DebugInfo/CXX/class.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/class.cpp`
Purpose: large mixed regression for class/struct/union debug info: forward declarations, virtual bases, vptr members, nested types, method declarations/definitions, anonymous namespace classes, and exception-mode destructor calls. Key symbols span `A`–`L`, `main`, `f1`, and multiple triple/std variations; integration is broad C++ DI generation. Study note: this is a foundational “many features at once” debug-info test.
