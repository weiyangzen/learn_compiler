# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonELFObjectWriter.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonELFObjectWriter.cpp`
Maps Hexagon fixup kinds and `HexagonMCExpr` variants to concrete ELF relocation numbers and marks TLS-relevant symbols as `STT_TLS`. It integrates directly with `HexagonAsmBackend::createObjectTargetWriter`, handles `FK_Data_8` specially as paired 32-bit reloc behavior on this 32-bit target, and otherwise uses a large exhaustive switch. Risk: missing or mismatched fixup/variant handling is a fatal error, so correctness depends on staying aligned with both `HexagonFixupKinds` and `HexagonMCExpr::VariantKind`.
