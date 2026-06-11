# Research: sources/llvm-project/clang/test/SemaCXX/enum-unscoped-nonexistent.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/enum-unscoped-nonexistent.cpp`
- Purpose: tests name lookup for member enumerators in templates when explicit specializations may or may not define a given enumerator.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: `Base::a`, template `S<T>::E`, explicit specializations for `char`, `short`, `int`, methods `f`, `g`, `h`.
- Dependencies/integration: combines current-instantiation lookup, non-dependent base lookup, specialization-dependent enum members, constant evaluation, and delayed template diagnostics.
- Risks: subtle lookup timing: `a` must resolve to base member, while `b` is type-dependent and can fail only on instantiation. Easy area for premature or missing diagnostics.
- Study notes: `f()` and `g()` intentionally contrast non-dependent base lookup against dependent current-instantiation lookup.
