# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.cpp`
Implements textual printing of Hexagon MC instructions, bundles, and duplexes; duplexes print operand 1 then operand 0 separated by vertical tab, and `HasExtender` state controls `#`/`##` prefixes for extended operands and branch targets. Dependencies are `HexagonMCInstrInfo`, generated asm-writer code, and `HexagonBaseInfo` parse-bit constants; risk is that printing is stateful across instructions, so packet-end/extender handling must stay consistent with actual bundle structure.
