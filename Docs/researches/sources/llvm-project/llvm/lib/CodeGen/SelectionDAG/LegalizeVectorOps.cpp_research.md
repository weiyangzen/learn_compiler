# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp

Source group: `group-006307-693a126414c5`
Grouped report: `Docs/researches/groups/group-006307-693a126414c5_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp`
Purpose: implements `SelectionDAG::LegalizeVectors()`, a separate pre-type-legalization pass for illegal vector operations. It legalizes vector ops by promotion, custom lowering, target-specific expansion, or scalar unrolling, specifically to avoid introducing illegal scalar types too late.

Important symbols/configuration:
- `VectorLegalizer` owns the pass. `Run()` first detects whether any vectors exist, assigns topological order, legalizes nodes bottom-up, updates root, then removes dead nodes.
- `LegalizedNodes` caches rewritten `SDValue`s to avoid repeated legalization and to handle re-entry safely.
- `LegalizeOp()`:
  - legalizes operands first via `DAG.UpdateNodeOperands`
  - queries per-op action via `TargetLowering`
  - dispatches to `Promote`, `LowerOperationWrapper`, or `Expand`
- Promotion helpers:
  - generic `Promote()`
  - special cases for `INT_TO_FP`, `FP_TO_INT`, `SETCC`, strict FP ops, float reductions, `VECTOR_COMPRESS`
- Expansion helpers cover many vector-only decompositions:
  - load/store scalarization through `TLI.scalarizeVectorLoad/Store`
  - VP/select/fneg/fabs/fcopysign/rem expansions
  - integer/FP idioms such as `ExpandSEXTINREG`, `ExpandANY_EXTEND_VECTOR_INREG`, `ExpandZERO_EXTEND_VECTOR_INREG`, `ExpandBSWAP`, `ExpandBITREVERSE`
  - overflow, fixed-point, strict-FP, masked binop, vector math libcall lowering
- Fallbacks:
  - `DAG.UnrollVectorOp(Node)`
  - `UnrollStrictFPOp()` for chain-carrying strict ops
  - `UnrollVSETCC()` for elementwise comparisons

Dependencies:
- Strong reliance on `TargetLowering` legality queries and expansion hooks (`expandABS`, `expandCTTZ`, `expandVecReduce`, `expandREM`, `expandLoopDependenceMask`, etc.).
- Uses `TargetLibraryInfo`/RTLIB for vector math runtime-call lowering in `tryExpandVecMathCall()`.
- Consumes `SelectionDAG` helpers like `AssignTopologicalOrder`, `getSelect`, `getSplat`, `getVectorShuffle`, `UnrollVectorOverflowOp`.

Integration role:
- This pass handles op legality, not type legality. It is deliberately run before `LegalizeTypes` so scalarization/unrolling of legal-width vectors can still introduce illegal scalar element types, which `LegalizeTypes` will then fix.

Risks:
- Behavior is highly target-dependent; a wrong `TargetLowering` action matrix can cause poor fallbacks or recursion into bad legalization paths.
- Many expansions depend on specific secondary operations being legal (`AND/XOR/OR`, `SHL/SRA/SRL`, shuffle legality, scalar extract cheapness). If those assumptions drift, codegen quality or correctness can regress.
- Strict FP handling is fragile because chains/results must be preserved exactly while mixing vector and scalar fallback paths.
- Some heuristics choose between scalar unrolling and vector-bitcast expansion; these are performance-sensitive and architecture-dependent rather than purely semantic.

Study notes:
- The big `switch` in `LegalizeOp()` is the action selection map; `Expand()` is the implementation catalog.
- `ExpandSELECT`, `ExpandVSELECT`, and `ExpandVP_SELECT` are good examples of converting unsupported selects into mask algebra.
- The file-level comment is important: vector-op legalization is intentionally distinct from type legalization because scalarization can create new illegal scalar types.
