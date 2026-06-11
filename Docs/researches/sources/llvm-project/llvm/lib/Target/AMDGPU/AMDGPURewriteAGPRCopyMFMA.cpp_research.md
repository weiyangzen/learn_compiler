# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteAGPRCopyMFMA.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteAGPRCopyMFMA.cpp`
- Purpose: post-register-allocation machine pass that rewrites MFMA chains from VGPR-backed pseudos to AGPR forms when that can remove bank-crossing copies and possibly free enough VGPR pressure to unspill values.
- Main engine: `AMDGPURewriteAGPRCopyMFMAImpl`, especially `tryFoldCopiesToAGPR`, `tryFoldCopiesFromAGPR`, `tryReassigningMFMAChain`, `recomputeRegClassExceptRewritable`, and `eliminateSpillsOfReassignedVGPRs`.
- Rewrite criterion: `isRewriteCandidate` requires MAI/MFMA instructions with an AGPR-form opcode available via `AMDGPU::getMFMASrcCVDstAGPROp`.
- Register-allocation dependencies: relies on `VirtRegMap`, `LiveRegMatrix`, `LiveIntervals`, `LiveStacks`, and `RegisterClassInfo`; it unassigns live intervals, probes AGPR interference, then reassigns and mutates reg classes/opcodes only after a successful full-chain recoloring.
- Copy patterns handled: `%mfma_vgpr -> COPY -> agpr` and `agpr -> COPY -> vgpr -> mfma`; loop-phi cases are explicitly deferred.
- Spill recovery: scans spill-slot live intervals for VGPR-class stack slots, rewrites pure spill instructions to copies into new virtual regs, recomputes/splits intervals, and removes the stack object if reassignment succeeds.
- Integration role: sits late enough to observe physical assignments and exact interference, effectively acting as a cleanup optimization after greedy allocation/spilling decisions.
- Risks: correctness depends on live interval / reg matrix consistency; the pass preserves these analyses but performs nontrivial mutation. Comments note incremental LI updates are missing, phi handling is incomplete, and ordering heuristics are simplistic.
- Configuration/observability: `DEBUG_COUNTER` can selectively gate rewrites; `STATISTIC` counts rewritten MFMAs; both legacy and new-PM forms are present.
- Study notes: the pass is easiest to understand as “recolor a transitive MFMA def/use island into AGPR if every member can move together, otherwise abandon”.
