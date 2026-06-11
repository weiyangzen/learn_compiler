# Research: sources/llvm-project/llvm/include/llvm/MC/MCInstrAnalysis.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrAnalysis.h`
- Purpose and key symbols: target hook class for instruction semantics at MC level; default predicates (`isBranch`, `isCall`, `isReturn`, `isBarrier`, etc.) forward to `MCInstrInfo`/`MCInstrDesc`, while overridable methods cover stateful multi-instruction analysis, branch target evaluation, memory operand address evaluation, dependency-breaking idioms, and PLT scanning.
- Integration, risks, study notes: used by disassemblers/objdump-style tools and printers that need semantic interpretation beyond raw opcodes; comments explicitly call out stateful analyses like RISC-V `auipc/jalr` and AArch64 `adrp/ldr`, so consumers must call `updateState`/`resetState` correctly or results can silently degrade.
