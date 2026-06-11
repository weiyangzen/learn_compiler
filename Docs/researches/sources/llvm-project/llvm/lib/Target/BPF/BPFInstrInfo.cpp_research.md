# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFInstrInfo.cpp`
Implements `BPFInstrInfo`, mainly post-selection machine-instruction utilities. Key behaviors are physical register copies via `MOV_rr`/`MOV_rr_32`, post-RA expansion of `MEMCPY` pseudo into aligned load/store sequences, stack slot load/store emission, simple branch analysis/insertion/removal for unconditional `JMP`, and `getJumpTableIndex` pattern recovery from `JX` through `LDD`/`ADD_rr`/`LD_imm64`. Dependencies are the generated `BPFGenInstrInfo.inc`, register classes, and the late pseudo strategies defined in TableGen/lowering. Risks center on assumption-heavy pattern matching, alignment-driven memcpy expansion, and intentionally limited branch analysis that rejects most conditional forms.
