# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-dllexport.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-dllexport.cpp`
Purpose: test dllexport/dllimport behavior on Windows Itanium and PlayStation Itanium-like targets for ordinary classes, explicit template instantiations, nested classes, and member-pointer references. Important symbols are exported `s`, template `c<T>`, `outer<T>::inner`, and the `USEMEMFUNC` macro that forces member function references. Dependencies are Itanium mangling with Windows-style DLL storage classes and target-specific import semantics. Study note: one key distinction is that `outer<char>::inner::f` stays undeclared/import behavior differs between Windows Itanium and PS targets.
