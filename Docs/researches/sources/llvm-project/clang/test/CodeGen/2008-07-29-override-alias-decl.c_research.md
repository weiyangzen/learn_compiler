# Research: sources/llvm-project/clang/test/CodeGen/2008-07-29-override-alias-decl.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-07-29-override-alias-decl.c`
Purpose: checks weak alias declarations resolve calls through the alias, not a bogus forward declaration. Important symbols are `x`, alias `f`, caller `h`; integration is alias symbol emission.
