# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-heapallocsite.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-heapallocsite.cpp`
Purpose: checks `!heapallocsite` metadata on `new` expressions in normal calls, invokes, and default arguments under CodeView. Key symbols are `Foo`, `Bar`, globals `gv_foo/gv_bar`, functions `doit`, `useinvoke`, `foo`, `bar`. Study note: this ties heap allocation sites back to allocated type debug nodes.
