# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.h`
Purpose: declaration of Lanai-specific `TargetInstrInfo` overrides and small opcode classifiers. Important symbols: stack-slot detection helpers, compare/select/branch optimization hooks, memory-offset query APIs, and inline helpers `isSPLSOpcode`, `isRMOpcode`, `isRRMOpcode`. Dependencies/integration: used by register info, subtarget, post-RA passes, and generic codegen passes needing Lanai instruction semantics. Risks/study notes: classifier helpers are reused in frame-index elimination and memory-combining logic, so opcode-set drift would cause backend inconsistencies.
