# Research: sources/llvm-project/llvm/lib/CodeGen/TailDuplicator.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TailDuplicator.cpp`
Purpose: utility implementing CFG tail duplication, including PHI repair, SSA repair, branch rewriting, and dead-block cleanup.

Important symbols/configuration:
- Tunables: `tail-dup-size`, `tail-dup-indirect-size`, `tail-dup-pred-size`, `tail-dup-succ-size`, `tail-dup-verify`, `tail-dup-limit`.
- Entry flow: `initMF()`, `tailDuplicateBlocks()`, `tailDuplicateAndUpdate()`.
- Profitability/safety checks: `shouldTailDuplicate()`, `isSimpleBB()`, `canCompletelyDuplicateBB()`, `canTailDuplicate()`.
- Mutation helpers: `processPHI()`, `duplicateInstruction()`, `updateSuccessorsPHIs()`, `appendCopies()`, `removeDeadBlock()`.
- SSA repair uses `MachineSSAUpdater` plus custom `SSAUpdateVals` bookkeeping.

Dependencies:
- Extensive Machine IR APIs: CFG, PHIs, branch analysis/insertion, register classes, SSA updater, size opts, profile hooks.
- Relies on `TargetInstrInfo` branch analysis being accurate except where explicitly guarded.

Integration role:
- Core reusable engine behind pass wrappers and potentially layout-time duplication.
- Handles both pre-regalloc and post-regalloc modes, with much stricter SSA/PHI handling pre-regalloc.

Risks:
- Many target-specific corner cases are explicitly blocked: unanalyzable fallthroughs, convergent ops, calls/returns pre-regalloc, `INLINEASM_BR`, Darwin CFI duplication, PHIs with subregs.
- CFG/SSA updates are intricate; partial duplication of loop headers is handled by synthetic copies into unduplicated predecessors.
- Simple-block fast path and merge-with-layout-predecessor path have different semantics and must stay aligned with PHI updates.

Study notes:
- `shouldTailDuplicate()` encodes most policy; `tailDuplicate()` encodes mechanics.
- The file is full of bug-avoidance checks documented inline, useful for understanding historical failure modes.
