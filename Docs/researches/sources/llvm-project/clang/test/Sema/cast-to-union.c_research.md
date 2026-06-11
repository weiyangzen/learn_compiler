# Research: sources/llvm-project/clang/test/Sema/cast-to-union.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/cast-to-union.c`
Purpose: GNU-extension and error coverage for casting to union types. `union u` permits casts from `int` but rejects casts from `int *`, `unsigned`, and `double` because those types are not present as union members; it also checks initialization rules and compile-time-constant requirements. Integration role: semantic handling of the GNU union-cast extension. Study note: the difference between allowed cast form and allowed initializer form is explicitly exercised.
