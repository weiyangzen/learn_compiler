# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/basic.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/basic.cpp`
Purpose: regression for temporary binding through a member function return path. `E<T>::Bar` returns `Foo(C())`, ensuring a temporary `C` binds to `const C&` without diagnostics. Integration is a small lifetime/reference-binding sanity test.
