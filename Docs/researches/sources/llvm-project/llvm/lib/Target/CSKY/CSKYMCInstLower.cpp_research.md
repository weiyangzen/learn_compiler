# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYMCInstLower.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYMCInstLower.cpp`
- Purpose: lowers `MachineInstr` to `MCInst` for asm/object emission.
- Important symbols/configuration: `CSKYMCInstLower::Lower`, `lowerOperand`, and `lowerSymbolOperand`; `lowerSymbolOperand` maps `CSKYII` machine operand flags to `CSKY::Specifier` variants such as `S_GOT`, `S_GOTOFF`, `S_ADDR_HI16`, `S_ADDR_LO16`.
- Dependencies: uses `AsmPrinter`, `MCContext`, `MCSymbolRefExpr`, and `MCSpecifierExpr`; depends directly on flag definitions from `CSKYBaseInfo.h` and specifier enum from `CSKYMCAsmInfo.h`.
- Integration role: this is the handoff from machine codegen to MC layer. Its specifier mapping must match both TableGen operand target flags and ELF relocation selection in the object writer.
- Risks: the `switch` is intentionally exhaustive and `llvm_unreachable` on unknown flags/types. Adding a new relocation/specifier in TableGen or lowering requires updating this file or assembly emission will crash.
- Study notes: compare this file with `CSKYELFObjectWriter.cpp` and `CSKYMCAsmInfo.cpp`; together they define the full symbol-flag to printed-syntax to relocation pipeline.
