# Research: sources/llvm-project/clang/test/PCH/designated-init.c.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/designated-init.c.h`
Purpose: heavy designated-initializer fixture with deeply nested tables, nested compound literals, and struct subobject designators. Important symbols are `FooTable`, `struct P1/Q1`, `l1`, and `test_foo()`. Dependencies/integration: designated init serialization, nested compound literals, and repeated field overwrites. Risk/study note: depth and repeated designators are the interesting stressors.
