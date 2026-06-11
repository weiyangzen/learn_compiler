# Research: sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.h

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.h`
- Declares `AArch64Disassembler`, a thin `MCDisassembler` subclass for this target.
- Key state is `std::unique_ptr<const MCInstrInfo> MCII`; constructor takes ownership of the target’s `MCInstrInfo`.
- Public API is minimal: `getInstruction(...)` for one-instruction decode and `suggestBytesToSkip(...)` for recovery after decode failure.
- Study note: the header shows the disassembler object is intentionally lightweight; almost all real behavior is in the `.cpp` helpers and generated tables.
