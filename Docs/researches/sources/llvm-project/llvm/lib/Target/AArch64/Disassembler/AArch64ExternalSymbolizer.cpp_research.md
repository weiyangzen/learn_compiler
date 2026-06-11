# Research: sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.cpp

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.cpp`
- Implements `AArch64ExternalSymbolizer::tryAddingSymbolicOperand`, the callback-driven bridge from decoded immediates to symbolic `MCExpr` operands and disassembly comments.
- Important logic splits by use case: branch targets resolve through `SymbolLookUp`; `ADRP`, `ADR`, `ADD{W,X}ri`, and `LDR{W,X}{ui,l}` reconstruct encoded instructions or target-specific reference types expected by Mach-O/`otool`-style callbacks; Mach-O variant kinds are translated by `getMachOSpecifier`.
- Dependencies are MC expression/context APIs (`MCExpr`, `MCBinaryExpr`, `MCUnaryExpr`, `MCSymbolRefExpr`), register encoding via `MCRegisterInfo`, and AArch64 asm info/specifier enums.
- Integration role: this does not decode instructions; it enriches already-decoded `MCInst`s with symbolic operands or comment-stream annotations such as symbol stubs, Objective-C references, literal pools, and page/pageoff forms.
- Risks/study notes: behavior is ABI/object-format sensitive and callback-contract sensitive; the code intentionally returns `false` for some recognized instructions after annotating comments so the InstPrinter still prints raw immediates correctly.
