# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/sizeofpack.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/sizeofpack.cpp`
Purpose: positive coverage for `sizeof...` appearing in array bounds, return types, aliases, SFINAE, and C++20 requires expressions. Important symbols include `make_array1`, `make_array`, `X::get_t`, `cxx_throw`, `mkcoords`, and `GH81436::func`; risks are low because this is almost entirely compile-only success coverage.
