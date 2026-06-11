# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr.cpp`
Purpose: validates composition rules for `no_builtin` attributes with default settings, per-builtin CLI disables, multiple disables, and full `-fno-builtin`.  
Important symbols/configuration: functions `normal`, `no_builtins`, `no_memcpy`, `no_memcmp`, `no_both`, plus `caller`; check prefixes `CIR-DEF`, `CIR-SPC`, `CIR-BTH`, `CIR-ALL` model incremental attribute accumulation.  
Dependencies/integration role: serves as the main matrix test for attribute set unioning between source annotations and global compiler options, both on definitions and emitted call attributes.  
Risks/study notes: this is mostly attribute-set semantics; failures would likely show up as missed or duplicated `nobuiltins` entries, especially when explicit source attributes should override “normal” default behavior under `-fno-builtin`.
