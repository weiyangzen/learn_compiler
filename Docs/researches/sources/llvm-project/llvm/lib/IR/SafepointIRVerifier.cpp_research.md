# Research: sources/llvm-project/llvm/lib/IR/SafepointIRVerifier.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/SafepointIRVerifier.cpp`
Purpose: verifies LLVM IR invariants around `gc.statepoint`, specifically illegal use of unrelocated GC pointers after safepoints. It is a post-insertion and post-transform sanity check, not a full semantic proof.

Important symbols/configuration:
- `PrintOnly`: `cl::opt<bool>` test mode; emits diagnostics instead of aborting.
- `CFGDeadness`: computes dead blocks and dead edges without mutating CFG, using dominator reachability plus constant conditional branch propagation.
- `BasicBlockState`: per-block dataflow state with `AvailableIn`, `AvailableOut`, `Contribution`, and `Cleared` for safepoint-clearing blocks.
- `getBaseType`, `BaseType`: classify pointer provenance as `NonConstant`, `ExclusivelyNull`, or other constant-derived; this drives legal compare exceptions.
- `GCPtrTracker`: main dataflow engine. Tracks relocated values, valid unrelocated defs, and poisoned defs.
- `InstructionVerifier`: reports invalid uses; special-cases PHIs and `CmpInst`.
- `isGCPointerType`: hardcodes GC heap as addrspace(1), explicitly matching the example GC model.

Dependencies:
- Dominator-based reasoning (`DominatorTree`, reverse postorder).
- Statepoint IR constructs (`GCStatepointInst`, `GCRelocateInst`).
- Type inspection helpers (`containsGCPtrType`) across pointers/vectors/arrays/structs.
- Legacy and new PM integration via `FunctionPass` and `SafepointIRVerifierPass`.

Integration role:
- Runs as an IR verification pass after safepoint insertion or later transforms.
- Models safepoints as clearing availability of relocated GC pointers, then checks whether subsequent uses only reference available/relocated values or explicitly allowed unrelocated comparisons.
- Supports both legacy pass creation and direct helper `verifySafepointIR(Function&)`.

Risks:
- The verifier is intentionally sufficient-not-necessary, so legal code may still trigger false positives.
- There is a documented unresolved false-positive case around PHI “generations” after control-flow merges.
- `select` poisoning/unrelocated handling is explicitly marked TODO.
- Correctness relies on addrspace(1) convention; other collectors need matching policy.
- Dataflow mutates `AvailableIn` destructively during verification, so `GCPtrTracker::verifyFunction` consumes the tracker by rvalue.

Study notes:
- Read this as a three-state pointer lattice: relocated, unrelocated, poisoned.
- The dead-edge handling matters for PHI legality; it avoids validating infeasible incoming paths.
- `transferInstruction` is the core semantic model: statepoint clears availability, GC-typed defs add availability.
- Compare handling is the main escape hatch for reorderable, non-dereferencing uses.
