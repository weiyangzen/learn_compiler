# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.h`
Defines the target expression type and its `VariantKind` enum for Hexagon relocation/specifier syntax, plus the extension/relocation metadata flags exposed to other MC components. This header is the enum/source of truth that must stay consistent with `HexagonMCAsmInfo`, the code emitter’s relocation tables, and the ELF object writer.
