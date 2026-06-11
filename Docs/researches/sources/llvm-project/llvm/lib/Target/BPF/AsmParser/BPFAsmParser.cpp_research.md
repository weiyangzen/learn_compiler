# Research: sources/llvm-project/llvm/lib/Target/BPF/AsmParser/BPFAsmParser.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/AsmParser/BPFAsmParser.cpp`
Purpose: parses BPF verifier-style assembly syntax into `MCInst`s.
Important symbols/configuration: `BPFAsmParser`, `BPFOperand`, `PreMatchCheck()` enforcing same-dst constraints on some forms, token/operator parsing with `equalIsAsmAssignment=false`, custom statement-start rules for `*`, register/immediate/operator tokenization, special diagnostics from generated matcher.
Dependencies: generated `BPFGenAsmMatcher.inc`, `BPFMCAsmInfo`, `BPFMCTargetDesc`, `MCParser`.
Integration role: textual assembly frontend for BPF, including unusual non-mnemonic-first syntax.
Risks: parser is highly grammar-specific and token-driven; many operators are split into separate tokens manually (`==`, `!=`, `<<`, etc.), so syntax regressions are easy.
Study notes: key difference from AVR is `HasMnemonicFirst = 0` style parsing.
