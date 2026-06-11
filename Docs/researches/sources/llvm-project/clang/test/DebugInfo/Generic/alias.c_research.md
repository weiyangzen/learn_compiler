# Research: sources/llvm-project/clang/test/DebugInfo/Generic/alias.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/alias.c`
Exercises recursive/global aliases: `__global_alias`, `global_alias_2`, and `__global_alias_2_alias` should become chains of `DIImportedEntity` nodes pointing back to the real globals. The risk is flattening or losing alias indirection in debug metadata.
