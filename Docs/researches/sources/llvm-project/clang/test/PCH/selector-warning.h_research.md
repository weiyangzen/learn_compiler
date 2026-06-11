# Research: sources/llvm-project/clang/test/PCH/selector-warning.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/selector-warning.h`
Helper Objective-C implementation designed to emit selector warnings only once per unimplemented selector spelling. `Foo::foo` assigns multiple `@selector(...)` forms, with expected warnings on `ok`, `NotOK`, `clNotOk`, and `instNotOk`. Integration role is selector table serialization and duplicate-warning suppression.
