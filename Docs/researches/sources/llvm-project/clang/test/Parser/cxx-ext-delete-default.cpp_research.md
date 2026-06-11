# Research: sources/llvm-project/clang/test/Parser/cxx-ext-delete-default.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ext-delete-default.cpp`
- Purpose: ensures `= delete` / `= default` are accepted as C++11 extensions in C++98 mode with warnings.
- Key items: `struct A`, deleted copy operations, defaulted ctor/dtor, free `f() = delete`.
- Role / risks / notes: language-mode gating test; useful when studying extension diagnostics rather than syntax itself.
