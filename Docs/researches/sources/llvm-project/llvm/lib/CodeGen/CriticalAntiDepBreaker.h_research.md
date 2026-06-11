# Research: sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.h

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.h`
- Purpose: declares the `CriticalAntiDepBreaker` post-RA anti-dependence breaker and its state layout.
- Important symbols: inheritance from `AntiDepBreaker`; public lifecycle methods `StartBlock`, `BreakAntiDependencies`, `Observe`, `FinishBlock`; private helpers mirroring the `.cpp` implementation.
- Dependencies: `BitVector`, base anti-dep support, machine-code forward declarations, STL `map`/`vector`.
- Integration role: defines the per-block/per-region state needed by the scheduler: register-class consistency (`Classes`), live-range references (`RegRefs`), liveness indices (`KillIndices`, `DefIndices`), and immutable/live constraints (`KeepRegs`).
- Risks: header/file mismatch is worth noticing. `AllocatableSet` is declared as a `const BitVector` but is not initialized in the `.cpp` constructor shown and is not referenced there; if this declaration reflects the real build, it would force construction concerns or indicate stale/dead interface state.
- Study notes: this header makes clear the class is physreg-oriented, not SSA-vreg-oriented; all interesting rename legality is computed from target register topology and machine operands.
