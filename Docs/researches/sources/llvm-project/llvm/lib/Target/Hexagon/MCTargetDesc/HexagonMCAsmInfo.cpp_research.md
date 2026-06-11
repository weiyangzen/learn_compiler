# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCAsmInfo.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCAsmInfo.cpp`
Sets Hexagon assembly syntax properties: directives, comment style, alignment, ELF/CFI behavior, inline-asm sentinels, and the `@specifier` names for `HexagonMCExpr` variants. Its integration role is assembler/parser-facing target syntax definition, and the main study point is the `atSpecifiers` table because it must stay aligned with `HexagonMCExpr::VariantKind`.
