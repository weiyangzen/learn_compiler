# Research: sources/llvm-project/clang/test/Sema/attr-target-mv-bad-target.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-mv-bad-target.c`
Purpose: negative test proving `target(...)` multiversioning is rejected on unsupported targets (`arm-none-eabi`). It uses redeclarations with different targets plus a `default` definition; integration role is preventing accidental multiversioning enablement on unsupported backends.
