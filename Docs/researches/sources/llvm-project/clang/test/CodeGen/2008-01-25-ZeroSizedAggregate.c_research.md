# Research: sources/llvm-project/clang/test/CodeGen/2008-01-25-ZeroSizedAggregate.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-25-ZeroSizedAggregate.c`
Purpose: broad zero-sized-aggregate ABI/layout regression. Important symbols are zero-sized bitfield-only structs `S2411`, `S2525`, empty structs, address-of-zero-sized field in `struct Y`, and comments about dropping zero-sized args; integration is ABI edge handling.
