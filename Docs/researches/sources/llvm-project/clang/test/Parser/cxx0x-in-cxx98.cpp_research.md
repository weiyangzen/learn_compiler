# Research: sources/llvm-project/clang/test/Parser/cxx0x-in-cxx98.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx0x-in-cxx98.cpp`
- Purpose: warns on various C++11 features when parsed in C++98.
- Key items: inline namespace, variadic templates, rvalue refs, `final/override`, braced `new int {}`, `auto Auto::n`, conversion/member-pointer expressions.
- Role / risks / notes: language-mode compatibility coverage, not deep parser recovery.
