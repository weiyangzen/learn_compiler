# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp/chunk-92f38da71d75-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp/chunk-92f38da71d75-00002-of-00003_research.md` |
| 3 | 524288-555220 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp/chunk-92f38da71d75-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-92f38da71d75-00001-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

**Purpose:** Implements core `TargetLowering` behavior for LLVM SelectionDAG lowering: libcall creation, tail-call eligibility checks, memory-op lowering choices, demanded-bits/vector-element simplification, `setcc` folding, jump-table relocation defaults, inline asm constraint handling, and default target hook implementations.

**Important symbols and behavior:**
- `TargetLowering::TargetLowering`, destructor, `getTargetNodeName`, `isPositionIndependent`: base construction and simple target defaults.
- `isInTailCallPosition`: validates tail-call position by checking function tail-call disabling, return attributes, and `isUsedByReturnOnly`.
- `parametersInCSRMatch`: checks whether call arguments passed in callee-saved registers match incoming live-ins.
- `TargetLoweringBase::ArgListEntry::setAttributes`: maps LLVM IR call parameter ABI attributes into lowering metadata, including `sret`, `byval`, `inalloca`, `preallocated`, Swift attrs, alignment, and indirect type.
- `makeLibCall`: constructs SelectionDAG call lowering for runtime libcalls, with signed/zero extension decisions and softening metadata.
- `findOptimalMemOpLowering`: chooses legal/safe scalar or vector memory operation types for fixed-size memory lowering, respecting alignment, misalignment support, operation limit, and overlapping access allowance.
- `softenSetCCOperands`: lowers soft-float comparisons into runtime comparison libcalls, including ordered/unordered predicates and two-call combinations.
- Jump-table helpers: `getJumpTableEncoding`, `getPICJumpTableRelocBase`, `getPICJumpTableRelocBaseExpr`, `expandIndirectJTBranch`.
- Demanded-bit optimization:
  - `ShrinkDemandedConstant`
  - `ShrinkDemandedOp`
  - `SimplifyDemandedBits`
  - `SimplifyMultipleUseDemandedBits`
  - `SimplifyDemandedVectorElts`
  - `combineShiftToAVG`
- Target hook defaults:
  - `computeKnownBitsForTargetNode`
  - `computeKnownBitsForTargetInstr`
  - `computeKnownFPClassForTargetInstr`
  - `ComputeNumSignBitsForTargetNode`
  - `SimplifyDemandedBitsForTargetNode`
  - `SimplifyDemandedVectorEltsForTargetNode`
  - undef/poison and NaN target-node hooks.
- Boolean helpers: `isConstTrueVal`, `isConstFalseVal`, `isExtendedTrueVal`.
- `SimplifySetCC` and helpers fold many integer/FP compare patterns, including bit tests, rotate/funnel-shift comparisons, `ctpop`, truncation checks, boolean compares, `and/or` masks, exact rem/div-related cases, and compare canonicalization.
- Inline asm handling:
  - `getConstraintType`
  - `LowerXConstraint`
  - `LowerAsmOperandForConstraint`
  - `getRegForInlineAsmConstraint`
  - `AsmOperandInfo::{isMatchingInputConstraint,getMatchedOperand}`
  - `ParseConstraints`
  - `getMultipleConstraintMatchWeight`
  - `getSingleConstraintMatchWeight`
  - `getConstraintPreferences`
  - `ComputeConstraintToUse`
- Division helpers visible at the end:
  - `BuildExactSDIV`
  - partial `BuildExactUDIV`, ending mid-expression in this chunk.

**Dependencies:** Heavy SelectionDAG/CodeGen integration through `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `MVT`, `KnownBits`, `DAGCombinerInfo`, `MachineFunction`, `MachineRegisterInfo`, `TargetMachine`, `TargetRegisterInfo`, `RTLIB`, `InlineAsm`, and IR attributes/types. It also depends on target hooks exposed by `TargetLoweringBase`/`TargetLowering`, data layout endianness, legality queries, memory access legality, and libcall mappings.

**Integration role:** This file is a central target-independent lowering and DAG-combine support layer. Targets inherit or override these hooks to customize legality, known-bits reasoning, inline asm lowering, comparison lowering, memory operation expansion, and runtime helper calls. The visible code is used both before and after legalization, with many folds explicitly guarded by `LegalTypes`, `LegalOperations`, `isBeforeLegalize`, or target legality queries.

**Risks and invariants:**
- Many transforms depend on poison/undef preservation, one-use checks, legal operation checks, and exact/nuw/nsw/disjoint flag handling. Several paths explicitly drop flags after simplification.
- Vector handling is conservative for scalable vectors; many cases return early because element counts are unknown.
- Endianness-sensitive bitcast and vector-element logic is mostly little-endian in the visible code, with TODOs for big-endian coverage.
- Inline asm constraint parsing has ABI/user-facing consequences; mismatched tied operands can trigger fatal errors.
- Libcall softening assumes target libcall availability and reports fatal usage/internal errors when missing.
- Some transforms intentionally avoid min-size functions, cheap target operations, opaque constants, or legal immediates to prevent regressions.

**Study notes:**
- Read `SimplifyDemandedBits` as the main optimization engine: it both computes known bits and opportunistically rewrites DAG nodes.
- Track `DemandedBits` versus `DemandedElts`; many vector folds are correct only because unused lanes can become undef.
- Pay attention to `Depth` and `SelectionDAG::MaxRecursionDepth`; recursive reasoning is deliberately bounded.
- `SimplifySetCC` is a dense collection of canonicalization and target-cost-sensitive compare folds; study by pattern family rather than linearly.
- The target hook defaults are conservative. Backend-specific behavior depends on overrides outside this chunk.
- This chunk is partial; `BuildExactUDIV` is incomplete here, so later division-combine behavior cannot be fully summarized from this view alone.

### Chunk 2: `chunk-92f38da71d75-00002-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

Partial chunk of `TargetLowering.cpp` implementing generic `SelectionDAG` legalization/expansion paths when a target lacks direct support or when a cheaper canonical lowering exists.

Purpose:
- Lowers integer div/rem by constants into magic-multiply, shifts, rotates, and compare/select sequences: `BuildSDIV`, `BuildUDIV`, `buildSDIVPow2WithCMov`, `buildUREMEqFold`, `buildSREMEqFold`, plus wide-constant helpers like `expandDIVREMByConstant`, `expandUDIVREMByConstantViaUREMDecomposition`, and `expandUDIVREMByConstantViaUMulHiMagic`.
- Rewrites/expands many generic DAG ops into target-legal pieces: funnel shifts/rotates, `CLMUL*`, count-leading/trailing zeros, popcount, bit reverse/byte swap, min/max, saturating add/sub/shift, average/absolute-difference, overflow-detecting add/sub/mul, reductions, fixed-point mul/div, FP-to-int saturation, unaligned/scalarized vector memory ops, and TLS emulation.
- Contains FP-specific canonicalization and classification support: `getSqrtInputTest`, `getNegatedExpression`, `expandFCANONICALIZE`, `expandCONVERT_FROM_ARBITRARY_FP`, `expandFP_TO_{SINT,UINT}`, `expandUINT_TO_FP`, `expandFMIN*`/`FMAX*`, and `expandIS_FPCLASS`.

Important symbols/configuration:
- Central dependency is `SelectionDAG` node construction plus legality probes like `isOperationLegalOrCustom`, `isTypeLegal`, `getTypeToTransformTo`, `getSetCCResultType`, `getShiftAmountTy`, and `DAG.computeKnownBits`.
- Constant-division lowering uses `SignedDivisionByConstantInfo` / `UnsignedDivisionByConstantInfo` and `APInt` arithmetic heavily; many transforms are gated by target hooks and legalization phase booleans (`IsAfterLegalization`, `IsAfterLegalTypes`).
- Vector-aware helpers include `turnVectorIntoSplatVector`, `expandVP*` variants, `getLegalMaskAndStepVector`, `clampDynamicVectorIndex`, and scalable/fixed-length checks.
- Memory/legalization helpers depend on endianness and ABI layout: `scalarizeVectorLoad/Store`, `expandUnalignedLoad/Store`, `IncrementMemoryAddress`, `getVectorSubVecPointer`.
- Emulated TLS lowering is explicit via `LowerToTLSEmulatedModel`, constructing `__emutls_v.<name>` and calling `__emutls_get_address`.

Dependencies/integration role:
- This code is the generic fallback layer between IR-like DAG ops and target-specific instruction selection. It assumes target backends override legality/custom hooks; when they do not, these routines synthesize legal DAGs.
- Interacts with DAG combine/legalize pipelines through `Created` worklists, `DAGCombinerInfo`, strict/non-strict FP opcodes, and careful avoidance of illegal intermediate types after type legalization.
- Several algorithms cite Hacker’s Delight / compiler-rt-derived formulas, so this file is a repository of target-independent lowering recipes rather than target policy itself.

Risks and edge cases visible here:
- Semantics are delicate around poison/undef, signed zero, NaN/sNaN, denormals, exact division flags, and strict FP. Many transforms explicitly bail out when semantics cannot be preserved.
- Wide integer and vector expansions can explode in cost; code contains multiple guardrails (`canNarrowCLMULToLegal`, halving depth limits, size-opt bailout, scalarization fallbacks).
- Endianness materially affects split/merge load/store logic and wide multiply/libcall packing.
- Some transforms only support narrow cases: `expandFP_TO_SINT` only `f32 -> i64`; `expandUINT_TO_FP` only `i64 -> f64`; arbitrary-FP conversion supports only listed float8/float6/float4 source semantics in this chunk.
- Scalable vectors are often rejected or fatal in generic expansion paths (`scalarizeVectorLoad/Store`, reduction/fmin expansion cases), so callers must avoid these paths or split earlier.

Study notes:
- The main pattern is “query legality first, then choose the cheapest structurally correct synthesis.” Reading one family end-to-end (`BuildUDIV` or `expandCTTZ`) gives a good template for the rest.
- Division/remainder lowering is split across three styles: power-of-two special cases, magic-number multiplication, and decomposition for wide-by-constant cases.
- FP logic is split by semantic constraints more than by opcode: strictness, NaN propagation, denormal mode, and signed-zero behavior drive most branching.
- The file is a strong map of what LLVM considers canonical generic SelectionDAG expansions; target backends can often be understood by seeing which of these hooks they legalize/customize away.

### Chunk 3: `chunk-92f38da71d75-00003-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

Partial view of LLVM SelectionDAG target lowering utilities. This chunk implements generic expansion/legalization helpers used when a target does not directly support an operation or condition code.

Purpose:
- Expands vector splice, vector compress, count-trailing-true/active elements, partial reduction MLA, multi-result FP libcalls, condition-code legalization, vector op splitting, scalarized extracted vector loads, and callsite type metadata.
- Most functions construct replacement `SDValue` DAG nodes using `SelectionDAG` APIs while preserving chains, alignment, memory metadata, and target legality checks.

Important symbols:
- `TargetLowering::expandVectorSplice`: lowers `VECTOR_SPLICE_LEFT/RIGHT` through stack memory by storing two vectors, offsetting a pointer, then loading the result.
- `TargetLowering::expandVECTOR_COMPRESS`: lowers fixed-length `masked_compress` using stack writes, mask-driven output position tracking, and optional passthru preservation.
- `TargetLowering::expandCttzElts`: computes trailing element count via mask/step vectors and `VECREDUCE_UMAX`.
- `TargetLowering::expandPartialReduceMLA`: expands partial reduction multiply-accumulate ops by extending operands, multiplying if needed, extracting subvectors, and reducing with `ADD`/`FADD`.
- `canFoldStoreIntoLibCallOutputPointers`: checks whether stores of multi-result FP nodes can safely become libcall output pointers without cycles or nested call sequences.
- `TargetLowering::expandMultipleResultFPLibCall`: lowers a multi-result FP operation to a runtime libcall, optionally folding result stores into output pointer arguments.
- `TargetLowering::LegalizeSetCCCondCode`: legalizes or expands unsupported condition codes through swaps, inversion, boolean logic for `i1`, or compound ordered/unordered FP comparisons.
- `TargetLowering::expandVectorNaryOpBySplitting`: splits a vector n-ary op into legal low/high halves and concatenates them.
- `TargetLowering::scalarizeExtractedVectorLoad`: replaces vector-load-plus-extract with a scalar load when safe and profitable.
- `TargetLowering::setTypeIdForCallsiteInfo`: attaches callsite type info for indirect calls when call graph section or callsite info emission is enabled.

Dependencies and integration:
- Heavily depends on SelectionDAG primitives: `DAG.getNode`, `getLoad`, `getStore`, `getSetCC`, `getSetCCVP`, `CreateStackTemporary`, vector split/extract helpers, and memory ordering helpers.
- Uses LLVM codegen types and metadata: `EVT`, `MVT`, `SDNode`, `SDValue`, `LoadSDNode`, `StoreSDNode`, `MachineFunction`, `MachinePointerInfo`, `Align`, `RTLIB`, `CallLoweringInfo`.
- Integrates with target hooks such as `isOperationLegalOrCustom`, `getCondCodeAction`, `isCondCodeLegalOrCustom`, `allowsMemoryAccess`, `shouldReduceLoadWidth`, `getVectorIdxTy`, and libcall configuration.
- Memory-based expansions rely on fixed stack temporaries and stack pointer info, so they participate in normal DAG chain ordering and later instruction selection.

Risks:
- Stack-memory expansions are conservative but can be expensive and may inhibit optimization if not later cleaned up.
- `expandVECTOR_COMPRESS` explicitly rejects scalable vectors with `report_fatal_error`; scalable support must be target-provided.
- Store folding into libcalls is cycle-sensitive; incorrect predecessor analysis could create invalid DAG dependencies or nested call sequences.
- `scalarizeExtractedVectorLoad` must preserve memory ordering and alignment exactly; mistakes could affect volatile-like ordering semantics even for simple loads.
- Condition-code expansion has many legality-dependent paths; unsupported combinations intentionally hit `llvm_unreachable`.

Study notes:
- This code is a good map of LLVM’s “generic fallback” lowering style: check target legality first, then build equivalent SelectionDAG nodes with explicit chains and metadata.
- For vector lowering, note the recurring pattern: avoid scalable-vector generic expansion unless sizes are known, and preserve element counts through `EVT`/`ElementCount`.
- For memory transforms, track three things together: pointer calculation, `MachinePointerInfo`, and chain/result ordering.
- For FP condition expansion, ordered/unordered semantics are decomposed into simpler comparisons plus `AND`/`OR`, with VP variants handled separately through mask and EVL operands.
