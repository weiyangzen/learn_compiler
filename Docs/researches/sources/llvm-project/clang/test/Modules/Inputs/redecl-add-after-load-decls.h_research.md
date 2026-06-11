# Research: sources/llvm-project/clang/test/Modules/Inputs/redecl-add-after-load-decls.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-add-after-load-decls.h`
Declares incomplete `A`/`B`, extern vars/functions, namespace/class-scoped counterparts, imports `redecl_add_after_load_top`, and forms typedefs/constexpr uses before definitions are loaded. Role is add-redecl-after-load regression. Risk/study: late-added definitions must backfill earlier uses.
