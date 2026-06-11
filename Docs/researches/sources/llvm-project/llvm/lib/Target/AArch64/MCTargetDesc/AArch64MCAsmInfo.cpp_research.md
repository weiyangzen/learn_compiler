# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCAsmInfo.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCAsmInfo.cpp`
- **Purpose / symbols:** Defines target assembler properties for Darwin, ELF, Microsoft COFF, and GNU COFF, plus relocation-specifier stringification/parsing via `AArch64::getSpecifierName` and `parsePercentSpecifierName`. It also implements `AArch64AuthMCExpr` printing and `MCSpecifierExpr` relocatable evaluation.
- **Dependencies / integration:** Built on `MCAsmInfo*` base classes, `MCSpecifierExpr`, `Triple`, and `CommandLine`; the `-aarch64-neon-syntax` option selects generic vs Apple NEON dialect. These classes drive assembler syntax details such as comment string, pointer size, directives, exception model, and relocation spelling.
- **Risks / study notes:** `getSpecifierName` is the canonical map from enum to textual relocation modifier, so omissions or wrong strings propagate into parsing/printing/object writing. Darwin personality-symbol handling is target-specific and easy to regress because it deliberately bypasses generic GOT behavior.
