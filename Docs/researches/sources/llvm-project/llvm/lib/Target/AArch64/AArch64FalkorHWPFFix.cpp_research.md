# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64FalkorHWPFFix.cpp

Source group: `group-006400-7e2661b186a0`
Grouped report: `Docs/researches/groups/group-006400-7e2661b186a0_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FalkorHWPFFix.cpp`
- Purpose: implements a Falkor-only workaround for hardware prefetcher tag collisions in two phases. The early `FunctionPass` marks likely streaming/strided IR loads, and the late `MachineFunctionPass` rewrites colliding machine loads by copying the base register to a scratch GPR so the load’s encoded tag changes.
- Important symbols:
  - `FalkorMarkStridedAccesses` / `FalkorMarkStridedAccessesLegacy`: scans innermost `Loop`s, uses `ScalarEvolution` to recognize affine `SCEVAddRecExpr` pointer evolution, and attaches `FALKOR_STRIDED_ACCESS_MD`.
  - `FalkorHWPFFix`: no-vreg machine pass over innermost `MachineLoop`s.
  - `LoadInfo`, `getLoadInfo()`, `getTag()`, `makeTag()`: classify many AArch64 load opcodes, extract destination/base/offset encoding pieces, and compute the hardware-prefetch tag.
  - `TagMap`: `DenseMap<unsigned, SmallVector<MachineInstr *>>` keyed by computed tag.
  - Statistics/debugging: `NumStridedLoadsMarked`, `NumCollisionsAvoided`, `NumCollisionsNotAvoided`, `FixCounter`.
- Dependencies and configuration:
  - Hard-gated on `AArch64Subtarget::Falkor`.
  - Early pass requires `TargetPassConfig`, `LoopInfoWrapperPass`, `ScalarEvolutionWrapperPass`; preserves dominators/loop info/SCEV.
  - Late pass requires `MachineLoopInfoWrapperPass`, `MachineFunctionProperties().setNoVRegs()`, `LiveRegUnits`, `MachineRegisterInfo`, `TargetRegisterInfo`, `AArch64InstrInfo`.
  - Relies on `TII->isStridedAccess(MI)` during the machine phase, so the metadata-to-machine-instruction link is external to this file.
- Integration role:
  - `createFalkorMarkStridedAccessesPass()` runs before instruction selection to annotate IR.
  - `createFalkorHWPFFixPass()` runs after opcode selection/finalization, preserving CFG while inserting `ORRXrs` register-copy instructions and optionally a copy-back for pre/post-indexed loads.
- Risks:
  - `getLoadInfo()` is a large manual opcode whitelist; newly added/changed load opcodes will silently bypass the workaround until listed here.
  - Loads with `SP/WSP` base, symbol/global/CPI offsets, or tags that still collide after scratch substitution are skipped.
  - Fixing depends on finding a free non-reserved `GPR64`; register pressure can leave collisions unresolved.
  - Pre/post-index handling mutates tied operands and assumes exact operand layouts from the opcode tables.
- Study notes:
  - Read this as “metadata producer” plus “late machine rewriter”.
  - The key invariant is that only strided loads are worth protecting, but collisions are checked against all loads in the loop.
  - The inserted “MOV” is actually `ORRXrs Xd, XZR, Xn, #0`, chosen as a register copy in finalized machine code.
