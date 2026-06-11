# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonExpandCondsets.cpp

Source group: `group-006506-b1ce72f26b6f`
Grouped report: `Docs/researches/groups/group-006506-b1ce72f26b6f_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonExpandCondsets.cpp`

- Purpose: lowers mux/conditional-select style instructions into legal Hexagon conditional transfers, then optionally folds those transfers into predicated producer instructions while preserving live interval correctness.
- Important configuration:
  - `expand-condsets-tfr-limit` limits mux expansions.
  - `expand-condsets-coa-limit` limits register/segment coalescing.
- Core symbols:
  - `isCondset` recognizes `C2_mux`, `C2_muxii`, `C2_muxir`, `C2_muxri`, `PS_pselect`.
  - `split` rewrites a condset into `A2_tfrt`/`A2_tfrf` or conditional move-immediate forms.
  - `predicate` and `predicateInBlock` try to replace a conditional transfer with a predicated version of the reaching definition.
  - `coalesceSegments`/`coalesceRegisters` try to merge destination with one source to reduce later copies.
  - `updateLiveness`, `updateDeadFlags`, `updateKillFlags`, `distributeLiveIntervals` repair LiveIntervals after transformation.
- Dependencies: heavy use of `LiveIntervals`, `SlotIndexes`, `MachineDominatorTree`, `MachineRegisterInfo`, `HexagonInstrInfo`, `HexagonRegisterInfo`.
- Integration role:
  - This is the legalization/compression follow-up for earlier generation of `mux`/`pselect`.
  - It runs while still on virtual registers and is explicitly designed to preserve liveness information for the scheduler and later passes.
- Risks:
  - Transformation legality depends on kill flags, reaching-def queries, and conservative memory-move checks.
  - Many paths reject physical registers, multi-def instructions, volatile/atomic memory, unsupported subregister cases, or missing dominance.
  - The code intentionally delays implicit uses on predicated defs; live-range repair is subtle and easy to break.
  - `predicate` only handles `A2_tfrt`/`A2_tfrf`, not arbitrary conditional copies.
- Study notes:
  - The pass has two distinct phases: structural split, then opportunistic predication.
  - The liveness code is as important as the opcode rewrite; most complexity exists to keep `LiveIntervals` valid after splitting a single def into two predicated defs.
  - Identity muxes are collapsed to `COPY` early.
