# Research: sources/llvm-project/llvm/lib/MC/MCParser/MCTargetAsmParser.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/MCTargetAsmParser.cpp`
- Purpose: target-parser support code for instruction/directive parsing, including subtarget-state copying and directive dispatch compatibility logic.
- Important symbols/configuration: `MCTargetAsmParser` constructor/destructor, `copySTI`, `getSTI`, `parseDirective(AsmToken)`, and `areEqualRegs`.
- Dependencies: `MCSubtargetInfo`, `MCInstrInfo`, `MCContext`, `MCObjectStreamer`, `MCRegister`, current parser/token accessors inherited from the class interface.
- Integration role: sits between the generic assembler parser and target-specific parsers; `parseDirective` adapts old `ParseDirective` behavior into `ParseStatus` by checking both return value and token-consumption side effects, while `copySTI` safely forks subtarget state and starts a new object fragment when needed.
- Risks/edge cases: directive status disambiguation depends on lexer position comparison, so target parsers that consume tokens incorrectly can misreport `NoMatch` vs `Failure`; `copySTI` only creates a new fragment for object streamers with an existing fragment.
- Study notes: this file explains how LLVM preserves compatibility with older target parser interfaces and why subtarget changes during assembly need fragment boundaries to avoid mixed-STI emission.
