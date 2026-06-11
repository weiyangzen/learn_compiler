# Research: sources/llvm-project/clang/test/PCH/cxx1y-decltype-auto.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx1y-decltype-auto.cpp`
Purpose: regression for `decltype(auto)` and bit-field references through PCH. Important symbols are template `f(T t)` with `auto`/`decltype(auto)` locals and later instantiation with `struct Z { int x : 5; }`. Dependencies/integration: deduced reference type rules and bit-field binding diagnostics. Risk/study note: the failing `decltype(auto) d = (t.x);` path is the interesting one.
