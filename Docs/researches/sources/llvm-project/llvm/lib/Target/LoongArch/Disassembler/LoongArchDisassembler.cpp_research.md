# Research: sources/llvm-project/llvm/lib/Target/LoongArch/Disassembler/LoongArchDisassembler.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/Disassembler/LoongArchDisassembler.cpp`
Implements the MC disassembler for fixed-width 32-bit little-endian LoongArch instructions. Important symbols are `LoongArchDisassembler::getInstruction`, the register-class decoders (`DecodeGPRRegisterClass`, `DecodeFPR32RegisterClass`, `DecodeLASX256RegisterClass`, etc.), the generic immediate decoders, and the custom `DecodeAMOrUDInstruction` that disambiguates a shared encoding between `AMSWAP_W` and `UD`; the rest is driven by `LoongArchGenDisassemblerTables.inc`. Risks are mostly decode correctness and keeping custom decoders synchronized with instruction definitions and register classes; there is no variable-length handling because the implementation assumes exactly 4 bytes per instruction.
