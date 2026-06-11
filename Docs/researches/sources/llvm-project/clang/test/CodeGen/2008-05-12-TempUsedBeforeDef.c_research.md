# Research: sources/llvm-project/clang/test/CodeGen/2008-05-12-TempUsedBeforeDef.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-05-12-TempUsedBeforeDef.c`
Purpose: regression for loop codegen with volatile decrementing control and boolean expression arguments. Important symbols are globals `foo`, `bar`, volatile `baz`, local `qux`, and `bork(bar && foo, qux);`.
