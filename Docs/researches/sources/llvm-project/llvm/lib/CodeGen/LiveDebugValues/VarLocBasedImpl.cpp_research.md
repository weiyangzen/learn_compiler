# Research: sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/VarLocBasedImpl.cpp

Source group: `group-006285-0d865f9ccfcd`
Grouped report: `Docs/researches/groups/group-006285-0d865f9ccfcd_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/VarLocBasedImpl.cpp`
Purpose: implements the `VarLocBasedLDV` variant of `LiveDebugValues`, an optimistic dataflow pass that propagates post-regalloc variable locations across machine basic blocks and materializes new `DBG_VALUE` instructions where locations remain available.

Important symbols/configuration:
- `DEBUG_TYPE = "livedebugvalues"` and `STATISTIC(NumInserted, ...)`.
- `VarLoc` models one debug variable location state, including multi-location `DBG_VALUE_LIST` cases, entry-value variants, spill locations, wasm target-index locations, and the original `MachineInstr` to clone metadata from.
- `LocIndex` encodes `{location bucket, per-bucket index}` into a 64-bit ID; `kUniversalLocation` is the “every VarLoc appears here once” bucket used to deduplicate.
- `VarLocMap` maps `VarLoc <-> LocIndices`; `OpenRangesSet` tracks current live locations and separately tracks primary vs entry-value-backup ranges.
- Main transfer/dataflow methods are `process`, `join`, `transferDebugValue`, `transferRegisterDef`, `transferRegisterCopy`, `transferSpillOrRestoreInst`, `emitEntryValues`, `flushPendingLocs`, and `ExtendRanges`.

Dependencies:
- Heavily tied to `MachineFunction`/`MachineInstr`, `LexicalScopes`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetFrameLowering`, `TargetLowering`, and `DIExpression`.
- Uses `CoalescingBitVector` as the core sparse lattice/set representation.

Integration role:
- This is the concrete `LDVImpl` returned by `makeVarLocBasedLiveDebugValues()`.
- It bridges raw machine-location events after register allocation into propagated debug locations, including spill/restore/copy tracking and optional entry-value salvage.

Risks:
- Correctness depends on strict `LocIndex`/`VarLocMap` invariants, especially the assumption that the universal-location entry is present and ordered last.
- Entry-value backup handling is subtle; `removeEntryValue` and `cleanupEntryValueTransfers` must stay synchronized with transfer emission.
- Terminator bundles are explicitly skipped, so some spill-derived debug info is knowingly dropped there.
- Two transfer helpers return after the first handled candidate and include `FIXME` comments questioning that early exit.
- Memory-backed `DBG_VALUE` after regalloc is treated as unreachable here.

Study notes:
- Read the file in three layers: `VarLoc` representation, `OpenRangesSet` state transitions, then `ExtendRanges` worklist dataflow.
- The fragment-overlap precomputation (`OverlapMap`) is important because variable redefinitions erase overlapping fragments, not just exact fragment matches.
- The key mental model is “available expressions over machine locations,” but implemented as sparse sets of `VarLoc` IDs rather than direct register/spill facts.
