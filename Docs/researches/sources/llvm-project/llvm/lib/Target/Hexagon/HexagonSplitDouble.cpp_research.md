# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitDouble.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitDouble.cpp`
Purpose: MachineFunction pass that partitions splittable virtual 64-bit integer registers and rewrites profitable partitions into pairs of 32-bit virtual registers, reducing pressure/spill costs for some double-register code patterns. Important symbols/configuration are hidden opts `max-hsdr`, `hsdr-no-mem`, `hsdr-split-all`; core mechanisms are partitioning by non-fixed uses, loop-induction detection, profitability scoring, and instruction-specific splitters for loads/stores, immediates, combines, sign-extend, shifts, and `S2_asl_i_p_or`.

Dependencies/integration: depends on `MachineLoopInfo`, `HexagonInstrInfo`, `HexagonRegisterInfo`, `MachineRegisterInfo`, and double/int register classes; fixed instructions are left intact and bridged with `REG_SEQUENCE`. Risks/study notes: support is intentionally narrow and conservative, volatile/atomic memory ops are excluded, profitability heuristics are hand-tuned and can penalize loop induction usage, and unsupported opcodes hit `llvm_unreachable`, so any new 64-bit pattern needs explicit splitter coverage.
