# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCCodeEmitter.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCCodeEmitter.cpp`
- Purpose: lowers `MCInst` to CSKY machine-code bytes and records relocation fixups for the MC layer.
- Important symbols: `addFixup` marks selected `CSKY::Fixups` as PC-relative; `CSKYMCCodeEmitter::encodeInstruction` handles normal encoding plus pseudo expansion; `getTargetFixup` maps `MCSpecifierExpr` specifiers like `S_ADDR_HI16`, `S_GOTPC`, `S_PLT_IMM18_BY4` to target fixup kinds.
- Encoding helpers: `getImmOpValue*`, `getRegSeqImmOpValue`, `getRegisterSeqOpValue`, `getImmJMPIX`, `getBranchSymbolOpValue`, `getCallSymbolOpValue`, `getBareSymbolOpValue` convert operands into instruction-field encodings or emit `MCFixup`s when expressions are unresolved.
- Integration role: sits between TableGen-generated `getBinaryCodeForInstr` / `CSKYGenMCCodeEmitter.inc` and the assembler/object writer; `createCSKYMCCodeEmitter` is the registration hook used by target init.
- Pseudo handling: `expandJBTF`, `expandNEG`, `expandRSUBI`, and opcode remaps in `encodeInstruction` synthesize legal concrete instructions (`NOT`+`ADDI`, `BF16/BT16` + branch/jump, `BSR32`, `BR16/32`, `LRW*`, rotated/compare rewrites).
- Risks/study notes: fixup offsets are manually patched (`Fixups.back().setOffset(2)` in `expandJBTF`), so expansion size assumptions are critical; many helpers `assert`/`llvm_unreachable` on unexpected operand forms, so upstream instruction selection and asm parsing must normalize operands correctly.
