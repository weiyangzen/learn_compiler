# Research: sources/llvm-project/clang/test/CodeGen/sanitize-type-attr.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-type-attr.cpp`
Purpose: checks `sanitize_type` attribute attachment, suppression, template behavior, compiler-generated global init marking, and emitted global type metadata under TypeSanitizer. Important symbols are `NoTYSAN1`-`NoTYSAN3`, `TYSANOk`, templates, `force_instance`, `global1`, `global2`, `sx`, and `char_caller`; checks also inspect `!llvm.tysan.globals` entries. Dependencies are `-fsanitize=type` and source blacklist parsing; integration role is both function-attribute policy and global metadata emission. Risk/study notes: the file documents a behavior change around struct `SX` now receiving a type description, so expectations here may evolve.
