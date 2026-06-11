# Research: sources/llvm-project/clang/test/CodeGen/fat-lto-objects.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fat-lto-objects.c`
Purpose: end-to-end test for `-ffat-lto-objects` across full/thin/unified LTO, split-LTO units, ELF/COFF section names, and equivalence with normal LTO-emitted bitcode. Symbols `foo` and `test` are trivial; integration role is object-section embedding and module-flag configuration, not runtime codegen behavior.
