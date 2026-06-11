# Research: sources/llvm-project/clang/test/SemaTemplate/default-member-init.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-member-init.cpp`
Purpose: tiny regression that dependent names imported from a base do not break default member initializers.

- Configuration: C++20 `-verify`, no diagnostics.
- Important symbols: `Q::F`, `A<T>::E`, `using Q::F`, member `Q::F F = f;`.
- Dependencies: dependent base name lookup plus default member initialization.
- Integration role: ensures imported enum names/types remain usable as both type and enumerator source in a templated derived class.
- Risks: name hiding between enum type `F` and member `F` is the tricky part.
- Study notes: this is a concise name-lookup sanity check.
