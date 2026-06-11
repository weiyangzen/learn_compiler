# Research: sources/llvm-project/clang/test/Modules/diag-mappings-affecting.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/diag-mappings-affecting.c`
Purpose: ensures pruning non-affecting module map files happens before serializing diagnostic pragma mappings. Role: avoids corrupt serialized offsets when textual/non-affecting maps are present. Risk: silent compile-only regression.
