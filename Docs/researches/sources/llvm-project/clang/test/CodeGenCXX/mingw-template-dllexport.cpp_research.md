# Research: sources/llvm-project/clang/test/CodeGenCXX/mingw-template-dllexport.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-template-dllexport.cpp`
Purpose: tests dllexport/dllimport behavior for explicit template instantiations, extern templates, and nested class members on MinGW/Cygwin targets. Important symbols are `c<T>`, `outer<T>::f`, `outer<T>::inner::f`, and the `USEMEMFUNC` helper forcing references. Dependencies/integration: Windows visibility attributes applied to templated entities. Risks/study notes: especially checks that dllexport on an outer class template does not automatically export nested `inner::f`.
