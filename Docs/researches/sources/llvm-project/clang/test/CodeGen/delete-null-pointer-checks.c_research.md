# Research: sources/llvm-project/clang/test/CodeGen/delete-null-pointer-checks.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/delete-null-pointer-checks.c`
Purpose: validates `-fno-delete-null-pointer-checks` preserves null checks and emits `null_pointer_is_valid` when appropriate. Symbol `null_check` is the probe; study note is this is optimization-policy coverage rather than semantic frontend testing.
