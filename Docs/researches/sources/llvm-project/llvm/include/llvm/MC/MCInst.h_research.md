# Research: sources/llvm-project/llvm/include/llvm/MC/MCInst.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInst.h`
- Purpose and key symbols: defines the core MC instruction model: `MCOperand` as a tagged union (`kRegister`, `kImmediate`, `kSFPImmediate`, `kDFPImmediate`, `kExpr`, `kInst`) and `MCInst` as opcode/flags/location plus `SmallVector<MCOperand, 6>`. Construction is mostly via static factories like `createReg`, `createImm`, `createExpr`; printing/debug hooks are ABI-visible.
- Integration, risks, study notes: sits at the center of MC parsing/printing/encoding and depends on `MCRegister`, `MCExpr`, `MCContext`, `SMLoc`, `raw_ostream`; storage is non-owning for `MCExpr*`/`MCInst*`, indexing is unchecked except via `assert`, and all setters assume the current kind is already correct, so misuse becomes debug-only failure.
