# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.cpp

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.cpp`
Purpose: forms soft memory clauses for adjacent VMEM or SMEM load sequences when XNACK is enabled by artificially extending pointer live ranges across the clause. It prevents an in-clause load result from reusing/clobbering a pointer needed by later loads in the same clause.

Important symbols/configuration:
- Hidden option `amdgpu-max-memory-clause` defaults to `15`, matching hardware clause-counter limits.
- `SIFormMemoryClausesImpl` keeps subtarget/reginfo/LIS state and tracks occupancy limits (`LastRecordedOccupancy`, `MaxVGPRs`, `MaxSGPRs`).
- Classification helpers: `isVMEMClauseInst`, `isSMEMClauseInst`, `isValidClauseInst`.
- Core logic: `canBundle` checks def/use conflicts and tied/FI/physical hazards; `checkPressure` uses `GCNDownwardRPTracker`; `collectRegUses`/`processRegUses` accumulate lane-aware use/def maps.
- `run` scans blocks, grows candidate clauses, inserts `AMDGPU::KILL` after multi-instruction clauses, updates occupancy limits, and rebuilds affected live intervals.

Dependencies:
- Requires `LiveIntervals`, `SlotIndexes`, `GCNDownwardRPTracker`, `SIMachineFunctionInfo`, AMDGPU instruction classifiers (`isVMEM`, `isSMRD`, `isAtomic`), and register lane-mask utilities from `SIRegisterInfo`.
- Legacy PM pass explicitly requires `LiveIntervalsWrapperPass`; new PM fetches `LiveIntervalsAnalysis`.

Integration role:
- Acts after liveness information exists and before final codegen, shaping load grouping for XNACK-aware execution while preserving correctness by extending pointer lifetimes.
- Updates machine liveness metadata directly by inserting synthetic kills and recomputing intervals for touched virtual regs.

Risks:
- The in-file FIXME explicitly says the pressure heuristic is fundamentally approximate: it uses global rather than exact point pressure and ignores some pressure side effects/alignment fragmentation.
- Clause formation rejects many borderline cases conservatively (frame indices, tied operands, bundled/meta interactions, physical reg overlap), which may limit profitability.
- Recomputing intervals only for touched regs assumes local repair is sufficient; bugs here would surface as liveness/RA inconsistencies.

Study notes:
- The pass is easier to understand if viewed as “clause candidate growth + post-clause KILL insertion”.
- `Defs` vs `Uses` maps are central: defs catch load-result conflicts, uses determine which pointer-like regs need lifetime extension.
- Occupancy throttling via `MFI->limitOccupancy(LastRecordedOccupancy)` is a notable cross-pass side effect.
