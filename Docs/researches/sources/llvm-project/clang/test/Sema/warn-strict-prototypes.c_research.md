# Research: sources/llvm-project/clang/test/Sema/warn-strict-prototypes.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-strict-prototypes.c`
Large C-mode regression for `-Wstrict-prototypes`, including declarations, definitions, typedef’d function types, function pointers, casts, K&R definitions, attributes, and C23-specific wording. `CHECK` lines validate fix-its that insert `void` into empty parameter lists. Study note: this suite is as much about standards-evolution diagnostics as about classic prototype hygiene.
