# Research: sources/llvm-project/llvm/lib/Target/CSKY/AsmParser/CSKYAsmParser.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/AsmParser/CSKYAsmParser.cpp`
Purpose: large handwritten CSKY assembly parser, operand model, matcher diagnostics, pseudo-instruction rewriting, attribute parsing, and optional compressed-instruction emission. Key symbols: `CSKYAsmParser`, `CSKYOperand`, `matchAndEmitInstruction`, `processLRW`/`processJSRI`/`processJMPI`, operand-specific parsers, `validateTargetOperandClass`, and `.csky_attribute` handling; it depends heavily on generated matcher/compress code and `CSKYTargetStreamer`. Integration role: translates source asm into `MCInst`, injects constant-pool indirections for pseudo branches/loads, and enforces many ISA-specific operand constraints. Risks/study: this file is mutation-heavy, mixes parsing with lowering, and has many manual range/feature rules; study `CSKYOperand` predicates and `processInstruction` rewrites first.
