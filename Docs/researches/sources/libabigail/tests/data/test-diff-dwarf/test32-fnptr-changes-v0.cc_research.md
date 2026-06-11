# Research: sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v0.cc`
Function-pointer type-change fixture. `class S` has three function-pointer members taking/returning `int`; free API includes typedef `callback=int(*)(int)`, `fn0` returning it, `fn1` returning pointer-to-function returning `double`, and `fn2(callback)`. Integration role: compare function-pointer subtype evolution in fields, returns, and params.
