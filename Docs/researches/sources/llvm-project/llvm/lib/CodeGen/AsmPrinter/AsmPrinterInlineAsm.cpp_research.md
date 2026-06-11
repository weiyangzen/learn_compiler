# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinterInlineAsm.cpp

Source group: `group-006269-e399309426cb`
Grouped report: `Docs/researches/groups/group-006269-e399309426cb_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinterInlineAsm.cpp`
- Purpose: inline assembly handling for both module-level asm blobs and `INLINEASM`/`INLINEASM_BR` machine instructions, including operand substitution, parser invocation, and diagnostics.
- Important symbols/configuration:
  - `addInlineAsmDiagBuffer` stores inline-asm source in `SourceMgr` and associates source locations through `LocMDNode`.
  - `emitInlineAsm(StringRef, ...)` chooses between raw textual emission and integrated-assembler parsing via `MCAsmParser`/`MCTargetAsmParser`.
  - `EmitInlineAsmStr` expands GCC-style `$N`, `${N:mod}`, `${:special}`, variant groups, dialect switching, and block/MBB label references.
  - `emitInlineAsm(const MachineInstr *)` wraps emission with `#APP`/`#NOAPP`, warns on reserved-register clobbers, and routes the expanded text back through the parser path.
  - Hooks for targets: `PrintSpecial`, `PrintSymbolOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitInlineAsmStart`, `emitInlineAsmEnd`.
- Dependencies visible here: `MachineInstr`, `MachineModuleInfo`, `InlineAsm`, `MCParser`/lexer/target parser, `TargetRegisterInfo`, diagnostics, VFS/IOSandbox, and `TargetMachine`.
- Integration role: this is the translation layer between LLVM inline-asm operands/metadata and actual assembler text or MC parser input. It sits on the boundary between machine IR and target asm syntax.
- Risks:
  - Template expansion is syntax-sensitive and uses fatal errors for malformed placeholders/variant nesting.
  - Dialect handling is partly target-specific; only X86 explicitly flips parser dialect and MASM integer lexing.
  - Reserved-register clobbering is only diagnosed, not prevented.
  - Parser/VFS setup disables sandboxing for real filesystem access in IAS include search.
- Study notes:
  - Separate two flows: raw module asm blobs and `MachineInstr` inline asm.
  - Operand numbering walks `InlineAsm::Flag` descriptors manually; that logic is key for understanding failures in operand substitution.
