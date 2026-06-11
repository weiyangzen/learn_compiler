# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCExpandPseudos.cpp

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCExpandPseudos.cpp`
- Purpose: ARC machine pass that expands selected pseudo instructions into concrete instruction sequences.
- Important symbols:
  - `ARCExpandPseudos : MachineFunctionPass`
  - `getMappedOp`: maps `ST_FAR`/`STH_FAR`/`STB_FAR` pseudos to real store opcodes.
  - `expandStore`: materializes far-address store via `ADD_rru6` or `ADD_rrlimm` into a temp virtual register, then emits a store with offset `0`.
  - `expandCTLZ`: lowers `CTLZ` to `FLS_f_rr`, conditional move of `32` on `EQ`, then conditional reverse-subtract from `31` on `NE`.
  - `expandCTTZ`: lowers `CTTZ` to `FFS_f_rr` plus conditional move of `32` on `EQ`.
- Dependencies and integration:
  - Uses `ARCInstrInfo`, `ARCRegisterInfo`, `ARCSubtarget`, ARC condition codes from `ARCInfo`, and LLVM `MachineInstrBuilder`.
  - Intended as a post-isel cleanup/legalization pass for pseudos not directly encodable.
- Study notes:
  - Expansion is done in-place while iterating, with `NMBBI` saved before mutation.
  - New temporaries are allocated in `ARC::GPR32RegClass`.
- Risks:
  - No explicit preservation/transfer of extra flags beyond visible operands when rewriting.
  - Only three store pseudos and two bit-count pseudos are handled; unsupported pseudos simply fall through.
