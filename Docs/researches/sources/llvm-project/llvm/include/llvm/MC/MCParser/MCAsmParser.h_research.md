# Research: sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParser.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParser.h`
- Purpose and key symbols: abstract assembler parser interface. Owns `MCContext`, `MCStreamer`, `SourceMgr`, `MCAsmInfo`, `AsmLexer`, pending-error queue, parser flags, target parser hookup, rich token/expression parsing APIs, inline-asm/sema hooks, directive registration, and factory functions for GAS-like and MASM-like parsers.
- Integration, risks, study notes: this is the target-independent control plane; target/object extensions plug into it, and concrete parsers implement the syntax details. Pending errors and `addErrorSuffix` mean diagnostics may be staged and rewritten, so debug traces should account for delayed emission.
