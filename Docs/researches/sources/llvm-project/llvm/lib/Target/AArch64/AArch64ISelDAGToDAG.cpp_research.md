# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp/chunk-d7297ffcc384-00001-of-00002_research.md` |
| 2 | 262144-311497 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp/chunk-d7297ffcc384-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d7297ffcc384-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp`

**Purpose:** Implements the AArch64 SelectionDAG-to-DAG instruction selector. This chunk covers selector class setup, many ComplexPattern helpers, address-mode matching, immediate matching, tuple/register-sequence construction, custom lowering for AArch64 intrinsics, bitfield optimizations, SVE/SME multi-vector handling, pointer authentication selection, system register reads/writes, and the beginning of the main `Select` dispatcher.

**Important symbols and configuration:**
- `AArch64DAGToDAGISel` derives from `SelectionDAGISel`; `runOnMachineFunction` captures `AArch64Subtarget`.
- `AArch64DAGToDAGISelLegacy` wraps the selector for the legacy pass manager via `INITIALIZE_PASS`.
- `DEBUG_TYPE` is `aarch64-isel`; `PASS_NAME` is `AArch64 Instruction Selection`.
- Includes generated matcher code through `#include "AArch64GenDAGISel.inc"`.
- MSVC non-Clang debug builds use `#pragma inline_depth(0)` as a workaround for LLVM issue 114425.

**Key implementation areas:**
- Immediate selection:
  - `SelectArithImmed`, `SelectNegArithImmed` match AArch64 add/sub 12-bit immediates with optional `lsl #12`.
  - `SelectRDVLImm`, `SelectRDSVLShiftImm`, `SelectCntImm`, `SelectEXTImm` select scalable-vector-related multipliers.
  - SVE immediate helpers include `SelectSVEAddSubImm`, `SelectSVEAddSubSSatImm`, `SelectSVECpyDupImm`, `SelectSVELogicalImm`, `SelectSVEArithImm`, `SelectSVEShiftImm`, and `SelectSVESignedArithImm`.
  - NEON splat decoding helpers translate NEON `FMOV`, `MOVI`, `MOVIshift`, `MVNIshift`, `MOVIedit`, and `DUP` forms into SVE logical/add/sub/signed arithmetic immediates.

- Addressing modes:
  - `SelectAddrModeIndexed*`, `SelectAddrModeIndexedBitWidth`, `SelectAddrModeUnscaled`, `SelectAddrModeWRO`, and `SelectAddrModeXRO` select scaled immediate, signed immediate, unscaled, 32-bit register offset, and 64-bit register offset forms.
  - Folding profitability is guarded by `isWorthFoldingAddr`, `isWorthFoldingALU`, `isWorthFoldingSHL`, and `isWorthFoldingADDlow`.
  - Frame indices are converted to target frame indices with pointer type from `TargetLowering` and `DataLayout`.
  - SVE load/store addressing is centralized through `findAddrModeSVELoadStore`.

- Register operand and tuple helpers:
  - `SelectShiftedRegister`, `SelectShiftedRegisterFromAnd`, `SelectArithExtendedRegister`, and `SelectArithUXTXRegister` produce encoded shift/extend operands.
  - `narrowIfNeeded` and `Widen` synthesize subregister operations for AArch64 register-class constraints.
  - `createDTuple`, `createQTuple`, `createZTuple`, `createZMulTuple`, and `createTuple` build `REG_SEQUENCE` nodes for vector-list instructions.

- Intrinsic and custom node selection:
  - `SelectLoad`, `SelectPostLoad`, `SelectLoadLane`, `SelectPostLoadLane`, `SelectStore`, `SelectPostStore`, `SelectStoreLane`, and `SelectPostStoreLane` select NEON structured memory intrinsics.
  - `SelectPredicatedLoad`, `SelectContiguousMultiVectorLoad`, and `SelectPredicatedStore` cover SVE predicated/multi-vector memory forms.
  - `SelectDestructiveMultiIntrinsic`, `SelectUnaryMultiIntrinsic`, `SelectCVTIntrinsic`, `SelectCVTIntrinsicFP8`, `SelectClamp`, `SelectPExtPair`, and `SelectWhilePair` select many SVE/SME tuple-result intrinsics.
  - SME helpers include tile selection, multi-vector moves, `SelectMultiVectorLutiLane`, `SelectMultiVectorLuti`, and tile-slice matching.
  - Pointer authentication is handled by `SelectPtrauthAuth`, `SelectPtrauthResign`, and `extractPtrauthBlendDiscriminators`.
  - Memory tagging `tagp` is selected by `SelectTagP`, with a stack-slot fast path in `trySelectStackSlotTagP`.

- Bitfield and shift optimizations:
  - `tryBitfieldExtractOp`, `tryBitfieldExtractOpFromSExt`, and helpers recognize `AND`, shifts, `SIGN_EXTEND_INREG`, and existing machine bitfield nodes as `UBFM`/`SBFM`.
  - `tryBitfieldInsertOp` and `tryBitfieldInsertInZeroOp` recognize `BFM`, `BFI`, `BFXIL`, and `UBFIZ` opportunities.
  - `getUsefulBits` traces selected machine-node users to avoid preserving bits that are provably unused.
  - `tryShiftAmountMod` removes redundant shift-amount masking or arithmetic when AArch64 variable shifts already modulo the amount.

**Dependencies and integration role:**
- Depends heavily on LLVM CodeGen SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAG`, `MachineSDNode`, `MemSDNode`, `LoadSDNode`, `MachineMemOperand`.
- Uses AArch64 target metadata and generated definitions: `AArch64::` opcodes/registers/subregs/regclasses, `AArch64ISD`, `AArch64_AM`, `AArch64SysReg`, `AArch64PState`, `AArch64Subtarget`, `AArch64FunctionInfo`.
- Integrates with TableGen-generated DAG selection through `AArch64GenDAGISel.inc`; this file supplies custom cases that generic/generated matching cannot express or where profitability/subtarget checks are needed.
- The main `Select` dispatcher handles special nodes before falling back to generated selection via `SelectCode(Node)` later in the file, not visible in this chunk.

**Risks and edge cases:**
- Many transforms depend on exact constant ranges, one-use checks, known-bits analysis, and subtarget feature flags; incorrect matching can change flags, memory addressing legality, or register allocation constraints.
- Address-mode folding deliberately avoids some reusable expressions to prevent duplicating computations or increasing micro-ops on specific subtargets.
- Bitfield transforms are subtle: comments mention DAGCombine/simplify-demanded-bits altering masks, so helpers compensate with ignored-bit accounting.
- Some intrinsic selections return even when an opcode lookup fails, relying on “do nothing” behavior after optional `SelectOpcodeFromVT`; this is intentional-looking but easy to misread.
- Endianness affects vector indexed loads and ptrauth/system-register pair extraction behavior.
- System register selection must respect feature availability and readable/writeable flags; otherwise it falls back or refuses selection.

**Study notes:**
- Read this file as the handwritten companion to AArch64 TableGen instruction selection.
- The most reusable patterns are: match DAG shape, check legality/profitability, build target constants/register-class nodes, call `SelectNodeTo` or construct a machine node, transfer memory operands when needed, then replace uses/remove the old node.
- For AArch64 addressing, separate scaled immediate, unscaled immediate, reg+W extend, and reg+X offset forms; the helper names encode those choices.
- For SVE/SME, pay attention to tuple construction and subregister extraction. Many intrinsics return multiple vectors through one untyped tuple-like machine result.
- This chunk ends mid-way through `ISD::INTRINSIC_VOID` store handling, so later store cases, fallback selection, and `PreprocessISelDAG` are not visible here.

### Chunk 2: `chunk-d7297ffcc384-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp`

Partial view of AArch64 SelectionDAG instruction selection. This chunk maps legalized AArch64-specific DAG nodes and intrinsics to concrete NEON/SVE/SME machine opcodes, then defines helper matchers used by tablegen patterns or selector code.

Purpose:
- Selects NEON structured loads/stores, lane loads/stores, duplicate loads, and post-indexed variants for `LD1/LD2/LD3/LD4` and `ST1/ST2/ST3/ST4`.
- Handles SVE structured stores such as `aarch64_sve_st2`, `st3`, `st4`, and quad variants `st2q/st3q/st4q`.
- Provides addressing-mode recognizers for SVE indexed memory and SVE register-register scaled addressing.
- Adds late DAG preprocessing for selected AArch64 patterns before final instruction selection.

Important symbols and behavior:
- `SelectStore`, `SelectStoreLane`, `SelectPredicatedStore`, `SelectPostLoad`, `SelectPostStore`, `SelectPostLoadLane`, and `SelectPostStoreLane` are invoked with vector counts and target opcodes.
- NEON vector type dispatch is explicit through `MVT`, including integer, FP, FP16, and BF16 vector forms.
- Some single-lane 64-bit structured forms map to `LD1*/ST1*` opcodes even under `LD2/LD3/LD4` or `ST2/ST3/ST4` handling, e.g. `v1i64/v1f64`.
- `getPackedVectorTypeFromPredicateType()` converts scalable predicate types like `nxv16i1`, `nxv8i1`, `nxv4i1`, `nxv2i1` into packed scalable integer vector memory types, scaled by `NumVec`.
- `getMemVTFromNode()` extracts memory value type from `MemIntrinsicSDNode`, `MemSDNode`, selected AArch64 custom ISD nodes, and specific SVE/SME intrinsics.
- `SelectAddrModeIndexedSVE<Min, Max>()` recognizes base plus VL-scaled immediate addressing, including scalable stack frame indexes.
- `SelectSVERegRegAddrMode()` recognizes `base + offset`, `base + imm`, or `base + (reg << scale)` forms.
- `SelectAllActivePredicate()` delegates to `AArch64TargetLowering::isAllActivePredicate`.
- `SelectAnyPredicate()` accepts scalable vector predicates with `i1` element type.
- `SelectSMETileSlice()` matches SME tile slice offsets as immediate scaled offsets or register-plus-offset.
- `SelectCmpBranchUImm6Operand()` conservatively matches compare-branch immediates in a range that remains legal if branch conditions are later inverted.
- `SelectCmpBranchExtOperand<MatchCBB>()` matches byte/halfword zero/sign-extend forms for compare-branch pseudos.
- `tryFoldCselToFMaxMin()` folds certain scalar floating `FCMP` + `CSEL` patterns into `FMAXNM`/`FMINNM` machine nodes.
- `PreprocessISelDAG()` applies late transformations for `SCALAR_TO_VECTOR` bitcast hints and `AArch64ISD::CSEL` folding, then removes dead nodes if changed.

Dependencies:
- LLVM SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAGISel`, `CurDAG`, `MemSDNode`, `LoadSDNode`, `StoreSDNode`, masked memory nodes, `ConstantSDNode`, `ConstantFPSDNode`.
- AArch64 target namespaces and constants: `AArch64ISD`, `AArch64`, `AArch64CC`, `AArch64_AM`, `AArch64TargetLowering`.
- Type infrastructure: `EVT`, `MVT`, `ElementCount`, `TypeSize`, `LLVMContext`.
- Frame/layout information: `DataLayout`, `MachineFrameInfo`, scalable stack IDs.
- Intrinsic IDs from `Intrinsic::aarch64_*`.

Integration role:
- This is backend instruction-selection glue between AArch64 lowering/custom DAG nodes and final machine instructions.
- It complements TableGen-generated selection via `SelectCode(Node)` fallback.
- The helper matchers are likely referenced by AArch64 instruction patterns to validate addressing modes, predicates, tile slices, immediates, and extension operands.
- `createAArch64ISelDag()` constructs the legacy DAG-to-DAG selector pass for the AArch64 target.

Risks:
- Large explicit type-to-opcode tables are easy to desynchronize when adding new vector element types or new intrinsics.
- Operand indices in `getMemVTFromNode()` for intrinsics are fragile; incorrect indices would infer wrong memory types for SVE addressing selection.
- SVE indexed addressing depends on `MemVT.getSizeInBits().getKnownMinValue()` and VL scaling; wrong memory type inference can silently reject valid addressing modes or select invalid offsets.
- `tryFoldCselToFMaxMin()` is semantics-sensitive: it guards against NaN, signaling NaN, and signed-zero issues, but any expansion of conditions must preserve those exact FP semantics.
- `SelectCmpBranchUImm6Operand()` intentionally rejects some otherwise legal immediates to tolerate later branch reversal; relaxing it could introduce illegal pseudo lowering cases.

Study notes:
- Read this chunk as late, target-specific pattern recognition rather than generic optimization.
- The repeated NEON cases encode the architectural distinction between element width, vector register size, number of structured registers, and post-indexed forms.
- SVE memory addressing selection needs the memory type because offsets are scaled by the accessed vector size, not just by scalar element size.
- `PreprocessISelDAG()` is used here for transformations that are too late-sensitive for DAGCombine, especially the `FCMP`/`CSEL` to `FMAXNM/FMINNM` fold.
