# Research: sources/llvm-project/clang/test/Layout/ms-vtordisp-local.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-vtordisp-local.cpp`
Purpose: tests local scoping of `#pragma vtordisp` within functions, nested local classes, and nested scopes, under MS exception-enabled C++ parsing. Key symbols are `Base`, several local `HasVtorDisp*`/`NoVtorDisp*` classes, and the push/pop vs plain assignment pragma forms; `sizeof(...)` arrays force instantiation of each local type. Integration role: this verifies pragma-state stack handling in the parser/sema pipeline and its effect on MS record layout; main risk is leaking vtordisp state across function boundaries or nested local scopes.
