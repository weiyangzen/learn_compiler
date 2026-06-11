# Research: sources/llvm-project/clang/test/DebugInfo/Generic/names.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/names.c`
Purpose: tests `nameTableKind` selection in `DICompileUnit` for default, GNU pubnames, Apple, and targets without pubnames. Important config is `-gpubnames` and `-ggnu-pubnames`. Integration is compile-unit metadata policy; risk is low but target/tuning dependent.
