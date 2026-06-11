# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-delegating-ctors.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-delegating-ctors.cpp`
Purpose: checks C++11 delegating constructor semantics. Important symbols are `foo`’s overload set, good delegations (`foo() : foo(-1)`) and bad ones: direct cycle via `foo(bool)`, indirect cycle between `const float*` and `const float&`, and illegal mixed mem-init list `i(3), foo(3)`. Dependencies are constructor initialization analysis and cycle detection. Integration role: guards constructor graph validation and ensures deleted destructor use is diagnosed through delegated construction in `deleted_dtor`. Study note: this is a compact, high-value test because delegation bugs often manifest as infinite recursion or missed deletion checks.
