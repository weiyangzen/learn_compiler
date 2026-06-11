# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-system-header.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-system-header.cpp`
Purpose: tiny regression proving that being lexed from a system header does not change mangling. The tested symbols are placement `operator delete(void*, void*)` and `bar()`, both inside a `#line` region marked as system header. Integration role: protects against source-location-dependent name changes. Risk is low but historically real.
