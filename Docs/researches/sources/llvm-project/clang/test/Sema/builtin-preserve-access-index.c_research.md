# Research: sources/llvm-project/clang/test/Sema/builtin-preserve-access-index.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-preserve-access-index.c`
Purpose: generic builtin test for `__builtin_preserve_access_index` outside BPF-specific attribute contexts. Important cases include arity errors, qualifier-dropping return warnings, identity typing on pointers/scalars, member access on `struct s`, and use on statement expressions / arithmetic results. Integration role: confirms the builtin is type-transparent while preserving access-path metadata.
