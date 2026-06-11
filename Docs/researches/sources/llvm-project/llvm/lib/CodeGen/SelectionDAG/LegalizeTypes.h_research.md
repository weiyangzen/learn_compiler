# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.h

Source group: `group-006307-693a126414c5`
Grouped report: `Docs/researches/groups/group-006307-693a126414c5_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.h`
Purpose: private interface for `DAGTypeLegalizer`, including node-state encoding, legalization state tables, and the large helper surface used by per-kind legalization source files.

Important symbols/configuration:
- `DAGTypeLegalizer::NodeIdFlags` repurposes `SDNode::NodeId` as a mini state machine during legalization.
- Value-tracking uses stable `TableId` indirection instead of raw `SDValue` identity alone:
  - `ValueToIdMap`, `IdToValueMap`
  - transform maps: `PromotedIntegers`, `ExpandedIntegers`, `SoftenedFloats`, `PromotedFloats`, `SoftPromotedHalfs`, `ExpandedFloats`, `ScalarizedVectors`, `SplitVectors`, `WidenedVectors`, `ReplacedValues`
- `getTableId()` and `getSDValue()` remap through `ReplacedValues`, so all clients see the latest representative value.
- `NoteDeletion()` is the table-maintenance hook for RAUW/CSE: it records `Old -> New`, clears stale map entries, and erases old `SDValue` keys.
- The header exposes the full legalization API surface by category:
  - integer promotion/expansion
  - float softening/expansion/promotion/half-soft-promotion
  - vector scalarization/splitting/widening
  - generic split/expand utilities

Dependencies:
- Includes `SelectionDAG.h`, `TargetLowering.h`, `DenseMap`, and `MatchContext.h`.
- The declarations assume target-driven legality via `TargetLowering::{getTypeAction,getOperationAction,getTypeToTransformTo,...}`.

Integration role:
- This header is the shared contract across the type-legalization implementation split. It centralizes state ownership in `DAGTypeLegalizer` while allowing specialized `.cpp` files to implement opcode-specific rewrites against the same map/worklist/remap machinery.

Risks:
- The class is large and stateful; adding a new legalization mode requires consistent handling in maps, checks, and RAUW flows.
- `TableId` is `unsigned`; the comment notes overflow would require compaction, but no compaction implementation is shown here.
- `NoteDeletion()` erases only when `OldId != NewId`; this is intentional to preserve remap chains, but easy to misunderstand during maintenance.

Study notes:
- Treat the header as the taxonomy of legalization strategies and op families.
- The helper naming is systematic: `PromoteIntRes_*`, `ExpandFloatOp_*`, `SplitVecRes_*`, etc., which makes it useful as a navigation index into the rest of SelectionDAG legalization.
