# Research: sources/llvm-project/clang/test/CodeGen/verify-each.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/verify-each.c`
Purpose: ensures `-llvm-verify-each` actually inserts verifier runs in normal and ThinLTO backend pass pipelines. `foo` is the trigger, and the meaningful dependency is `-fdebug-pass-manager`; risk is verifier hooks missing from one pipeline variant.
