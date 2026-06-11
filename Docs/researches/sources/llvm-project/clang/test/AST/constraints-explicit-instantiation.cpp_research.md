# Research: sources/llvm-project/clang/test/AST/constraints-explicit-instantiation.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/constraints-explicit-instantiation.cpp`
Verifies explicit instantiation of a constrained class template instantiates the correct constrained member overloads. `A<N>::f` calls `canary1` or `canary2` depending on `requires`, and the checked template arguments indirectly prove candidate selection; risk is semantic changes in explicit-instantiation behavior for constrained members.
