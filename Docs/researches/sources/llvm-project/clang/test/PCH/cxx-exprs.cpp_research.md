# Research: sources/llvm-project/clang/test/PCH/cxx-exprs.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-exprs.cpp`
Purpose: PCH test for C++11 expression forms around `new` and array-new. Important symbols are template class `New<T>::clone()`, variadic `arr_new`, and use sites `clone_new` / `use_arr_new`. Dependencies/integration: copy-construction in `new`, braced array-new with pack expansion, and template body serialization. Risk/study note: simple API, but `new int[]{v...}` is a historically tricky AST form.
