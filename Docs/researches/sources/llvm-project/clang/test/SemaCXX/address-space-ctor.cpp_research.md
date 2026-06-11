# Research: sources/llvm-project/clang/test/SemaCXX/address-space-ctor.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-space-ctor.cpp`
Purpose: checks construction of objects in non-default address spaces under `-triple=spir` for C++14/17. `MyType` and the global `address_space(10)` objects `m1`/`m2` show that constructor viability currently does not bridge host/default and AS10 objects. Integration role is constructor overload resolution plus address-space object formation; the `FIXME` marks a known semantic gap.
