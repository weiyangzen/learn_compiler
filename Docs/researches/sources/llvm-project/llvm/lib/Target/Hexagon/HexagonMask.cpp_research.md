# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMask.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMask.cpp`
- Purpose: size optimization pass that replaces certain constant-extended `A2_tfrsi` immediates with `S2_mask` on v66+.
- Important symbols/config: `HexagonMask` pass, `replaceConstExtTransferImmWithMask`, `isShiftedMask_32`, and checks for `OptSize` plus `hasV66Ops`.
- Core logic: scans MIR for `A2_tfrsi` with large immediates, detects shifted-mask constants whose index/length fit 5 bits, inserts `S2_mask Len,Idx`, and erases the old transfer.
- Dependencies: Hexagon subtarget/instr info, `MathExtras`, MIR builders.
- Integration role: late code-size peephole gated strictly for `-Os`-like functions and ISA support.
- Risks: only triggers for a narrow immediate shape; pass returns `true` whenever eligible function/subtarget is processed even if no replacement occurs, which may over-report change to the pass manager.
- Study notes: `S2_mask` semantics are relied on for exact constant reproduction; verify downstream assembler/disassembler support if extending this.
