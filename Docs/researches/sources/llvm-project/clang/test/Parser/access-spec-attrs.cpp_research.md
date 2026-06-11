# Research: sources/llvm-project/clang/test/Parser/access-spec-attrs.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/access-spec-attrs.cpp`
Purpose: validates which attributes are permitted on C++ access specifiers. `public __attribute__((unavailable)):` must error, while `private __attribute__((annotate("foobar"))):` is accepted; an empty `annotate()` also errors. Integration role is attribute-placement grammar enforcement.
