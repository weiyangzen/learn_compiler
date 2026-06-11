# Research: sources/llvm-project/llvm/lib/Target/LoongArch/AsmParser/LoongArchAsmParser.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/AsmParser/LoongArchAsmParser.cpp`
MC-layer assembler parser for LoongArch: it parses registers/immediates/modifier syntax, runs the TableGen matcher (`LoongArchGenAsmMatcher.inc`), validates operand classes/ranges, and emits either matched `MCInst`s or expanded pseudo-instruction sequences. The core local types are `LoongArchAsmParser`, `LoongArchOperand`, and the small `Inst`/`InstSeq` helpers used by `emitLAInstSeq` and the many `emitLoadAddress*`, `emitLoadImm`, and `emitFuncCall` pseudo expanders; dependencies are the MC parser/streamer stack, LoongArch MC expr/register metadata, ELF relocation constants, and generated matcher code. Integration-wise this is the textual assembly entrypoint for both LA32/LA64, including `.option push/pop/relax/norelax` feature-state management and relocation-specifier checking; main risks are relocation/mnemonic drift versus TableGen/codegen pseudo expanders, many hard-coded relocation families, and subtle operand coercions such as FPR32-to-FPR64 conversion in `validateTargetOperandClass`.
