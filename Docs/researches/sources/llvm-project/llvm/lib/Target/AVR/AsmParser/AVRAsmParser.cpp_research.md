# Research: sources/llvm-project/llvm/lib/Target/AVR/AsmParser/AVRAsmParser.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AsmParser/AVRAsmParser.cpp`
Purpose: parses AVR assembly into `MCInst`s, including AVR-specific modifiers, odd syntax quirks, and directives.
Important symbols/configuration: `AVRAsmParser`, `AVROperand`, `parseRegister()` with register-pair `rX:rY` handling, case-insensitive register matching, `tryParseRelocExpression()` for `lo8/hi8/hh8/pm/gs`, optional commas, avrtiny register restrictions, literal directive handling for `.long/.word/.short/.byte`.
Dependencies: generated matcher `AVRGenAsmMatcher.inc`, `AVRMCExpr`, `AVRMCELFStreamer`, `MCParser` framework.
Integration role: front door for textual AVR asm and inline asm lowering to MC layer.
Risks: many GCC-compatibility quirks are manual; token/unlex logic around pair registers and relocation modifiers is easy to regress; directive handling contains special symbol-minus-symbol paths via target streamer.
Study notes: most parser behavior beyond TableGen lives here; study `parseOperand`, `parseInstruction`, and `validateTargetOperandClass` first.
