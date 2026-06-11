# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertWaitcnts.cpp

Source group: `group-006456-ae35b0ac8c39`
Grouped report: `Docs/researches/groups/group-006456-ae35b0ac8c39_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertWaitcnts.cpp`
Implements the AMDGPU machine pass that inserts and optimizes wait instructions (`s_waitcnt`, `s_wait_*cnt`, `s_waitcnt_depctr`, async-mark waits, related sequencing) so asynchronous memory/export/scheduler hazards are respected. This is a major correctness pass spanning pre-GFX12 and GFX12+ counter models.

Important symbols and configuration:
- Hidden flags and debug counters alter behavior: `amdgpu-waitcnt-forcezero`, `amdgpu-waitcnt-load-forcezero`, `amdgpu-expert-scheduling-mode`, plus debug counters for forcing EXP/LGKM/VM waits.
- `WaitEventType` models hazard-causing event classes beyond raw hardware counters, including VMEM subtypes, LDS/GDS, export locks, VGPR read/write classes, and async accesses.
- `WaitEventSet` is a compact bitset utility used heavily to reason about mixed pending events and out-of-order completion.
- `WaitcntGenerator` abstracts ISA-specific wait emission/editing. `WaitcntGeneratorPreGFX12` handles combined legacy waits; `WaitcntGeneratorGFX12Plus` handles split counters and optional expert scheduling depctr waits.
- `WaitcntBrackets` is the core analysis state: per-counter lower/upper score bounds, per-regunit scoreboards for VGPR/SGPR/SCC, VMEM type tracking, LDS DMA alias buckets, pending-event sets, and async mark history.
- `SIInsertWaitcnts` drives block traversal, merge/fixpoint propagation across CFG, loop-preheader flush heuristics, forced waits, VCCZ workaround logic, expert scheduling mode toggling, and end-of-wave cache/VGPR cleanup.

Dependencies and integration role:
- Depends on `AMDGPUWaitcntUtils`, `GCNSubtarget`, `SIMachineFunctionInfo`, `SIInstrInfo`, `SIRegisterInfo`, machine loop/postdom analyses, alias analysis, and AMDGPU ISA metadata (`HardwareLimits`, `InstCounterType`, `DepCtr` helpers).
- Integrates with both legacy and new PM pipelines and preserves CFG/AAManager where possible.
- Consumes machine-level instruction metadata and TSFlags predicates (`isVMEM`, `isDS`, `isSMRD`, `isVINTERP`, `usesASYNC_CNT`, etc.), so it is tightly coupled to TableGen-defined instruction properties.

Risks:
- This file encodes many architecture-specific hazard rules and counter semantics; regressions are easy when adding new opcodes or subtarget features.
- Mixed-event/out-of-order logic is conservative by design. Comments note missed precision, especially when multiple event types share a counter timeline.
- CFG merge logic in `WaitcntBrackets::merge` and async-mark truncation are correctness-critical and nontrivial.
- Preheader flush heuristics and expert scheduling mode are performance-sensitive; incorrect waits can either miscompile or over-serialize kernels.
- Several hardware workarounds are embedded here, notably VCCZ recomputation and barrier/exception safety behavior.

Study notes:
- The architecture is easier to follow in layers: event classification, scoreboard state (`WaitcntBrackets`), wait instruction generation (`WaitcntGenerator*`), per-block insertion, then whole-function fixpoint propagation.
- `generateWaitcntInstBefore`, `updateEventWaitcntAfter`, and `WaitcntBrackets::updateByEvent` are the core “consume before use / produce after issue” trio.
- GFX12+ support significantly changes the model: extended counters, combined load/ds or store/ds waits, optional expert scheduling, and depctr handling.
- The end of `run()` also performs adjacent responsibilities: scalar-store cache flush insertion, scheduling-mode toggles, and VGPR deallocation before `S_ENDPGM`.
