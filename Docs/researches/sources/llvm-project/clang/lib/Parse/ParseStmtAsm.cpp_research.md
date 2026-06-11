# Research: sources/llvm-project/clang/lib/Parse/ParseStmtAsm.cpp

Source group: `group-004957-461cb91e3e89`
Grouped report: `Docs/researches/groups/group-004957-461cb91e3e89_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseStmtAsm.cpp`
- Purpose: parses inline assembly statements for both Microsoft-style `__asm` blocks and GNU-style `asm(...)`, bridging Clang token parsing with LLVM MC asm parsing for MS inline asm.
- Key symbols: `ClangAsmParserCallback` adapts LLVM MC parser callbacks back into Clang semantic/parsing actions; `ParseMSAsmIdentifier` reparses asm token slices as C++ identifiers / member accesses; `buildMSAsmString` reconstructs token spelling into an asm buffer with token-to-buffer offset tracking.
- MS asm flow: `ParseMicrosoftAsmStatement` lexes either single-line or braced asm, tracks nested braces and comment semantics, converts tokens to a string, creates target-specific MC parser objects, runs `parseMSInlineAsm`, then lowers outputs / inputs / clobbers into `ActOnMSAsmStmt`.
- GNU asm flow: `ParseAsmStatement` distinguishes GCC-vs-MS syntax via `isGCCAsmStatement`; GNU parsing handles qualifiers (`volatile`, `inline`, `goto`), asm string, output/input operands, clobbers, and labels before calling `ActOnGCCAsmStmt`.
- Dependencies: tightly coupled to `Parser`, `Preprocessor`, `Sema` actions, `TargetInfo`, and LLVM MC components such as `MCAsmParser`, `MCTargetAsmParser`, `MCInstrInfo`, `MCSubtargetInfo`, `MCInstPrinter`, and `TargetRegistry`.
- Configuration / target behavior: MS inline asm is only supported on X86 triples here; GNU asm acceptance depends on language options like `AsmBlocks`, `GNUAsm`, and `SpeculativeLoadHardening`.
- Integration role: this file is the parser-side front-end for inline asm AST construction, translating surface syntax into semantic hooks and target-specific asm validation without directly owning asm semantics.
- Risks / edge cases: token-to-string offset mapping is fragile around macros / `.macro` constructs (`translateLocation` has an explicit FIXME); MS comment and brace handling depends on source line accounting; unsupported targets degrade to diagnostics plus empty stmt creation; some recovery paths intentionally consume whole lines / blocks to keep parser state sane.
- Study notes: useful entry points are `ParseAsmStatement`, `ParseMicrosoftAsmStatement`, and `ParseAsmOperandsOpt`; the callback class is the key to understanding how LLVM MC diagnostics and identifier lookups are projected back onto original Clang tokens.
