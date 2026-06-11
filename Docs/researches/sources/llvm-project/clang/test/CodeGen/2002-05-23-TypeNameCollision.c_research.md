# Research: sources/llvm-project/clang/test/CodeGen/2002-05-23-TypeNameCollision.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-05-23-TypeNameCollision.c`
Purpose: regression for conflicts among struct tags, typedef names, enum tags, and typedefs. Important symbols are `struct foo` / typedef `foo`, `enum bar`, typedef `bar`; integration role is name resolution during IR emission; risk is namespace collision.
