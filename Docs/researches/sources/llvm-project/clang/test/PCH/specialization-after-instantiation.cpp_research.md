# Research: sources/llvm-project/clang/test/PCH/specialization-after-instantiation.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/specialization-after-instantiation.cpp`
Purpose: checks that explicit specialization after an implicit instantiation is still diagnosed when the primary template came from PCH. `bar(A<double>*)` forces `A<double>::foo()`, and the `BODY` phase then defines a specialization that should be rejected as too late. Integration role is template instantiation bookkeeping through PCH boundaries.
