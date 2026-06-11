# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp/chunk-040df4c7275b-00001-of-00002_research.md` |
| 2 | 262144-342862 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp/chunk-040df4c7275b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-040df4c7275b-00001-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp`

**Purpose:** Implements SelectionDAG vector type legalization for illegal vector types. This chunk covers scalarizing one-element vectors, splitting oversized vectors, and the beginning of widening undersized vectors. It rewrites `SDNode`s into legal scalar/vector pieces while preserving chains, memory operands, masks, EVLs, flags, and target lowering hooks.

**Important symbols/configuration:**
- Core entry points:
  - `DAGTypeLegalizer::ScalarizeVectorResult`
  - `DAGTypeLegalizer::ScalarizeVectorOperand`
  - `DAGTypeLegalizer::SplitVectorResult`
  - `DAGTypeLegalizer::SplitVectorOperand`
  - `DAGTypeLegalizer::WidenVectorResult`
- Helper families are named by legalization mode and role, e.g. `ScalarizeVecRes_*`, `ScalarizeVecOp_*`, `SplitVecRes_*`, `SplitVecOp_*`, `WidenVecRes_*`.
- Uses `TargetLowering::LegalizeTypeAction` via `getTypeAction()` to decide whether operands/results are already scalarized, split, widened, legal, promoted, expanded, etc.
- VP/vector-predicated operations receive special handling for masks and explicit vector length through `SplitMask`, `DAG.SplitEVL`, and `GetWidenedMask`.
- Strict FP nodes require explicit chain result replacement, usually with `TokenFactor` after splitting/unrolling.
- Memory nodes preserve `MachineMemOperand`, `MachinePointerInfo`, alignment, AA metadata, address space, indexed/unindexed assertions, and scalable-vector offsets.

**Dependencies:**
- Local legalizer infrastructure from `LegalizeTypes.h`.
- SelectionDAG APIs: `DAG.getNode`, `getLoad`, `getStore`, `getMaskedLoad`, `getLoadVP`, `SplitVector`, `ExtractVectorElements`, `CreateStackTemporary`, `getVectorShuffle`, etc.
- Target hooks through `TLI`, including custom lowering, boolean contents, vector memory address calculation, scalarized vector load/store, VP legality, and memory address incrementing.
- LLVM support/ADT utilities: `SmallVector`, `SmallBitVector`, `MapVector`, `SetVector`, `TypeSize`, `Align`, `APInt`, `std::gcd`.

**Integration role:**
- This file is a central lowering bridge between target-independent DAG construction and target-legal machine DAGs.
- Scalarization converts `<1 x T>` operations into scalar `T` forms and rewraps only when needed by legal result types.
- Splitting decomposes vector operations into low/high halves, often using `CONCAT_VECTORS` to rebuild legal results for operand legalization.
- Widening pads illegal narrow vectors to target-preferred legal vector types, commonly with poison lanes, widened masks, or VP operations to keep inactive lanes non-trapping.
- It cooperates with target custom legalization via `CustomLowerNode` and `CustomWidenLowerNode` before generic rewrites.

**Risks and edge cases:**
- Boolean representation is target-sensitive. Several paths explicitly adjust vector boolean contents versus scalar boolean contents using `TLI.getBooleanContents()` and extension/truncation.
- Chain handling is high risk: strict FP, loads, stores, atomics, gathers/scatters, and VP loads/stores must replace old chain results correctly or introduce ordering bugs.
- Memory splitting/widening is sensitive to byte-sized element assumptions; non-byte-sized vectors often fall back to scalarized load/store paths.
- Scalable vectors have many special paths and explicit fatal errors for unsupported scalarization/extraction cases.
- Stack spill/load fallbacks are used for hard cases like cross-boundary insert/extract, VP splice/reverse, and some scalable subvector extraction; these preserve correctness but may be expensive.
- Trap safety is explicitly handled in `WidenVecRes_BinaryCanTrap`; widening trapping ops over poison/undef lanes is avoided unless VP masking can make inactive lanes safe.
- Endianness affects bitcast splitting/widening and integer joining/splitting.
- Some paths assert fixed vector constraints, e.g. shuffle construction, build-vector fallback, and power-of-two assumptions in truncate helpers.

**Study notes:**
- Start with the dispatcher functions; each switch maps `ISD::*` opcodes to a small legalization recipe.
- For scalarization, look for whether an operand is already scalarized or must be lane-0 extracted from an otherwise legal vector.
- For splitting, track `Lo`/`Hi` plus any side-result registration through `SetSplitVector` or `ReplaceValueWith`.
- For widening, note the default pattern: widen operands, create a wider op, and fill extra lanes with poison or mask them off.
- Memory legalization is best read separately from pure arithmetic legalization because it must update chains and pointer metadata.
- This chunk ends partway through `WidenVecRes_VP_GATHER`; behavior after that point is not visible here.

### Chunk 2: `chunk-040df4c7275b-00002-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp`

**Purpose:** This chunk implements SelectionDAG type legalization paths for vector widening. It rewrites illegal vector result or operand types into target-legal widened vectors, preserving original semantics through masks, subvector extraction/insertion, scalar unrolling, VP operations, masked memory ops, and chain replacement for side-effecting nodes.

**Important symbols and behavior:**
- `WidenVecRes_*`: widen vector results for scalar ops, selects, shuffles, reverses, `SETCC`, strict floating compares, active lane masks, and related nodes.
- `WidenVectorOperand`: dispatcher for widening illegal vector operands. It delegates by opcode and replaces the original node result unless the helper handles replacement directly.
- `WidenVecOp_*`: operand-widening implementations for casts, compares, stores, masked/VP stores, gathers/scatters, reductions, `VSELECT`, `IS_FPCLASS`, vector element operations, and conversions.
- `convertMask` and `WidenVSELECTMask`: special-case mask legalization to avoid scalarizing common `VSELECT` masks built from `SETCC` or logical combinations of `SETCC`.
- `ModifyToType`: utility to widen or narrow vectors with matching element types, optionally zero-filling inactive lanes.
- `findMemType`, `GenWidenVectorLoads`, `GenWidenVectorExtLoads`, `GenWidenVectorStores`: memory decomposition utilities for legalizing odd-width vector loads/stores using legal scalar/vector chunks.

**Dependencies visible in the chunk:**
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDNode`, `SDValue`, `SDLoc`, `EVT`, `MVT`, `ElementCount`, `TypeSize`.
- Target lowering policy: `TargetLowering`, `TLI.getTypeToTransformTo`, `TLI.getTypeAction`, `TLI.isTypeLegal`, `TLI.isOperationLegalOrCustom`.
- Memory modeling: `LoadSDNode`, `StoreSDNode`, `MaskedStoreSDNode`, `MaskedGatherSDNode`, `MaskedScatterSDNode`, VP store/scatter nodes, `MachineMemOperand`, `MachinePointerInfo`, `AAMDNodes`, `Align`.
- DAG opcodes from `ISD`, including vector, VP, strict FP, masked memory, reduction, compare, and conversion operations.

**Integration role:** This code sits in LLVM’s backend legalization pipeline. It bridges target-independent vector IR/DAG shapes and target-supported machine-legal types. It is especially important for targets that support only power-of-two vectors, have different legal mask element widths, or need VP/masked operations to preserve lane activity when widening.

**Risks and sharp edges:**
- Several paths assume fixed vectors; scalable vectors are rejected or handled by special GCD/subvector logic.
- `convertMask` is intentionally restrictive and asserts that inputs are `SETCC`, converted `SETCC`, or simple logical combinations.
- Some fallback paths scalarize or build vectors element-by-element, which is correct but may be expensive.
- Strict FP operations must preserve chain ordering; helpers explicitly replace chain results with `TokenFactor` or new chain values.
- Widened compare operands may use garbage lanes; comments note possible denormal-float performance concerns.
- Memory widening is alignment-sensitive. Wider loads are allowed only when simple and sufficiently aligned to avoid faults.
- Several cases call `report_fatal_error` when the legalizer encounters an unsupported widening shape.

**Study notes:**
- Track two separate problems: widening the data vector and widening the associated mask/index/vector-length metadata.
- For VP and masked operations, inactive widened lanes are usually controlled with widened masks or explicit EVL.
- For reductions, neutral elements are inserted into extra lanes unless a VP reduction can express the original active element count.
- For stores, the code prefers VP stores, then decomposed legal stores, then masked stores as fallback.
- For load/store decomposition, `findMemType` chooses legal scalar/vector memory types that divide the widened vector width cleanly.
- Chain replacement is a recurring correctness requirement for strict FP and memory nodes with multiple results.
