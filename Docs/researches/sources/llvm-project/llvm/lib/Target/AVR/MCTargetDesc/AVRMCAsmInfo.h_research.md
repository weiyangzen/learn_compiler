# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.h`
Purpose: declares AVR MC asm info and the AVR specifier enum namespace.
Important symbols/configuration: `AVR::Specifier` enum includes `S_HI8/S_LO8/S_HH8/S_HHI8`, `S_PM*`, `S_*_GS`, `S_DIFF*`; overrides `printSpecifierExpr()` and `evaluateAsRelocatableImpl()`.
Dependencies: `AVRMCExpr`, `MCAsmInfoELF`.
Integration role: shared definition point for AVR MC specifier identifiers.
Risks: specifier enum values become part of parser/emitter/object-writer contracts.
Study notes: read this before following modifier-related code paths elsewhere.
