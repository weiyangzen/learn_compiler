# Research: sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.h

Source group: `group-006284-1abc35bfb956`
Grouped report: `Docs/researches/groups/group-006284-1abc35bfb956_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.h`

- Purpose: declares the instr-ref implementation’s data model and APIs. Most of the file defines compact value/location abstractions used to make post-regalloc dataflow tractable.
- Important symbols:
  - `DebugVariableMap`: canonicalizes `DebugVariable` identities into compact `DebugVariableID`s.
  - `LocIdx`: dense handle for a tracked machine location; used as the main table index.
  - `ValueIDNum`: packed `(block, inst, loc)` identifier for a machine value; live-in/PHI values are encoded with instruction `0`.
  - `DbgOp`, `ResolvedDbgOp`, `DbgOpID`, `DbgOpIDMap`, `DbgValue`, `DbgValueProperties`: layered representation of debug operands before and after location resolution.
  - `FuncValueTable`: per-block storage for `LocIdx -> ValueIDNum`, with explicit block-table ejection for memory reduction.
  - `MLocTracker`, `VLocTracker`, `InstrRefBasedLDV`: main engine classes.
- Dependencies/configuration:
  - Pulls shared pass API from `LiveDebugValues.h`; uses LLVM ADTs (`DenseMap`, `IndexedMap`, `UniqueVector`, `SmallMapVector`, `SmallPtrSet`) and CodeGen/DebugInfo types.
  - DenseMap specializations for `LocIdx` and `ValueIDNum` are defined here, so these types are intended for pervasive hash-table use.
- Integration role:
  - This header is the contract between the pass wrapper and the instr-ref engine, and between implementation subcomponents inside the `.cpp`.
  - It exposes only the factory entrypoint indirectly via `InstrRefBasedLDV` inheritance from `LDVImpl`; most helpers are internal but test-visible via `LLVM_ABI_FOR_TEST` and the `InstrRefLDVTest` friend.
- Risks/edge cases:
  - `DbgValue` is intentionally size-capped (`MAX_DBG_OPS == 8`, target size <= 64 bytes); over-wide debug values degrade to `Undef`.
  - `ValueIDNum` and `LocIdx` are bit-packed and assert on overflow assumptions.
  - `FuncValueTable` uses block numbers as direct indexes; sparse or unexpected numbering would be costly or dangerous if invariants were violated elsewhere.
- Study notes:
  - The key mental model is: `DbgValue` tracks abstract variable values, `MLocTracker` tracks concrete machine storage, and `TransferTracker` later joins them.
  - `VLocTracker::considerOverlaps` is the fragment-overlap kill mechanism; that matters for partial-variable correctness.
