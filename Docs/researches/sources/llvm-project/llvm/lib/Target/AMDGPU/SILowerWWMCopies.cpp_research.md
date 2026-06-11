# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.cpp`
Purpose: lowers post-regalloc `WWM_COPY` pseudos back to `COPY`, surrounding them with EXEC save/restore so the copy executes in whole-wave mode.

Important symbols/configuration:
- `SILowerWWMCopies` holds optional `LiveIntervals`, `SlotIndexes`, and `VirtRegMap`.
- `isSCCLiveAtMI` queries SCC liveness from `LiveIntervals`; if unavailable, it conservatively assumes SCC is live.
- `addToWWMSpills` records physical VGPRs used by WWM copies into `SIMachineFunctionInfo` so full-lane state is preserved in prolog/epilog.
- `run` scans for `AMDGPU::WWM_COPY`, emits `insertScratchExecCopy` / `restoreExec`, then rewrites opcode to `AMDGPU::COPY`.

Dependencies:
- AMDGPU target info plus `SIMachineFunctionInfo`.
- Optional `VirtRegMap` is used to discover the allocated physical VGPR behind a virtual destination.
- Optional `SlotIndexes`/`LiveIntervals` support exact insertion/liveness handling.

Integration role:
- Post-regalloc cleanup/expansion for WWM semantics.
- Couples with WWM spill support in `SIMachineFunctionInfo` and SGPR spill infrastructure.

Risks:
- `addToWWMSpills` contains a visible `FIXME: VRM may be null here` but dereferences `VRM` unconditionally for virtual regs.
- The pass assumes `WWM_COPY` is always a VGPR copy (`assert(TII->isVGPRCopy(MI))`).
- SCC liveness fallback is conservative, so missing LIS may over-preserve but should avoid miscompile.

Study notes:
- The pass is intentionally narrow: it does not optimize across adjacent `WWM_COPY`s, and the TODO explicitly mentions that.
- Its core effect is not the opcode rewrite but the EXEC-mask manipulation inserted around the copy.
