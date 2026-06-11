# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitConst32AndConst64.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSplitConst32AndConst64.cpp`
Purpose: post-RA pass that expands `CONST32` and `CONST64` pseudos into concrete transfer instructions when small-data mode is disabled, avoiding the register-allocation problem that would arise if this were done earlier. Important behavior: `CONST32` becomes `A2_tfrsi`; `CONST64` writes `isub_lo` and `isub_hi` halves separately using `TargetRegisterInfo::getSubReg`.

Dependencies/integration: runs only when `useSmallData()` is false or object-file small-data support is disabled; it requires `NoVRegs` machine code and is inserted in pre-sched2. Risks/study notes: high/low splitting is purely 32-bit word decomposition, so any semantic constraints about sign/constant extenders are deferred to later codegen stages.
