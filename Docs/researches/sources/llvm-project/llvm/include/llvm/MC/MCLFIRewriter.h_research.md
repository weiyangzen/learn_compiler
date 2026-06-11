# Research: sources/llvm-project/llvm/include/llvm/MC/MCLFIRewriter.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCLFIRewriter.h`
- Purpose and key symbols: abstract instruction rewriter for LFI-style transformations. Holds `MCContext`, owned `MCInstrInfo`/`MCRegisterInfo`, enable/disable state, convenience predicates (`isCall`, `mayLoad`, `mayModifyRegister`, etc.), diagnostics helpers, and pure virtual `rewriteInst`.
- Integration, risks, study notes: designed to sit between parsed/emitted `MCInst`s and an output `MCStreamer`; `onLabel` supports label-aware optimizations such as guard elimination. Register/instruction queries are metadata-driven, so target correctness depends on the supplied `MCInstrInfo`/`MCRegisterInfo` being accurate for the rewritten stream.
