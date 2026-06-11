# Research: sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations-register.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations-register.c`
No-diagnostic regression for `-Wmissing-variable-declarations` on a register variable bound to `asm("rsp")`. Purpose is to ensure special low-level declarations are exempt. Integration role is guarding against false positives in target-/ABI-specific code.
