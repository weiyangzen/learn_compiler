# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp/chunk-91113d06dff9-00001-of-00002_research.md` |
| 2 | 262144-413380 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp/chunk-91113d06dff9-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-91113d06dff9-00001-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp`

Visible chunk implements the front half of LLVM GlobalISel’s `LegalizerHelper`, the per-instruction transformer used by legalization to turn illegal generic MIR into legal, lower-level generic MIR, libcalls, or target-custom legal forms.

**Purpose and Role**

`LegalizerHelper::legalizeInstrStep` is the main dispatcher. It queries `LegalizerInfo::getAction` and routes each instruction to `libcall`, `narrowScalar`, `widenScalar`, `bitcast`, `lower`, `fewerElementsVector`, `moreElementsVector`, or target custom legalization. It coordinates with `MachineIRBuilder`, `MachineRegisterInfo`, `TargetLowering`, `CallLowering`, and `GISelChangeObserver`.

**Important Symbols**

- `LegalizerHelper` constructors wire `MIRBuilder`, `Observer`, `MRI`, `LI`, `TLI`, optional `Libcalls`, and optional value tracking.
- Type decomposition helpers:
  - `getNarrowTypeBreakDown`
  - `insertParts`
  - `extractGCDType`
  - `buildLCMMergePieces`
  - `buildWidenedRemergeToDst`
  - `mergeMixedSubvectors`
- Libcall machinery:
  - `getRTLibDesc`
  - `createLibcall`
  - `simpleLibcall`
  - `conversionLibcall`
  - `createMemLibcall`
  - `createAtomicLibcall`
  - `createFCMPLibcall`
  - FP environment/mode helpers: `createGetStateLibcall`, `createSetStateLibcall`, `createResetStateLibcall`
- Scalar legalization:
  - `narrowScalar`
  - `widenScalar`
  - focused helpers for shifts, merges, extracts, inserts, overflow arithmetic, saturated arithmetic, multiply overflow, and vector/scalar casts.
- Lowering:
  - `lower`
  - `lowerLoad`
  - `lowerStore`
  - `lowerBitcast`
  - `lowerConstant`
  - `lowerFConstant`
- Vector legalization:
  - `fewerElementsVector`
  - `moreElementsVector`
  - shuffle/elements helpers
  - reduction helpers
- Memory helpers:
  - `getStackTemporaryAlignment`
  - `createStackTemporary`
  - `createStackStoreLoad`
  - `reduceLoadStoreWidth`
  - `scalarizeVectorBooleanStore`

**Dependencies**

This file depends heavily on LLVM CodeGen GlobalISel infrastructure: `MachineIRBuilder`, `GenericMachineInstrs`, `LegalizerInfo`, `CallLowering`, `GISelValueTracking`, `MIPatternMatch`, `MachineMemOperand`, `MachineFrameInfo`, `TargetLowering`, `RuntimeLibcallUtil`, and `LowLevelTypeUtils`. It also uses IR-level types and predicates from `llvm/IR/Instructions.h` and APInt/math utilities.

**Configuration and ABI-Relevant Behavior**

Libcall lowering maps generic opcodes and LLT bit widths to `RTLIB::Libcall` entries. Supported widths are explicit and narrow: integer libcalls commonly support 32/64/128; floating libcalls commonly support 32/64/80/128. Call ABI handling is delegated to `CallLowering`, with calling convention selected from `LibcallLoweringInfo`.

Tail-call libcall conversion is conservative through `isLibCallInTailPosition`, checking return attributes, following copies/returns, and special casing memory libcalls. Memory libcalls mark returned destination arguments for `memcpy`, `memmove`, and `memset`.

Stack temporaries are used for `sincos`, `modf`, FP state functions, and generic store-load conversions. Alignment is derived from power-of-two byte size with optional minimum alignment.

**Key Implementation Patterns**

Scalar narrowing frequently decomposes values using `G_UNMERGE_VALUES`, performs operations on pieces, then rebuilds with merge-like instructions. Scalar widening wraps source operands in extensions, changes destination registers to temporary wide registers, then truncates or casts back.

Vector fewer-elements legalization splits operands into smaller vectors or scalars, emits equivalent per-piece operations, then merges results. It has generic multi-element handling for many opcodes, with special handling for PHIs, reductions, shuffles, bitcasts, load/store width reduction, and extract/insert element cases.

Load/store lowering is careful about memory type size versus byte storage size, non-power-of-two widths, endianness, alignment, and vector memory types. Big-endian support is explicitly missing for some load splitting paths.

Multiway shift narrowing is notable: for wide scalar shifts with many target-sized parts, it can split directly into many pieces rather than recursively halving. Constant shifts use direct source-part selection; variable shifts build select chains over word-shift cases and combine intra-word carry bits.

**Risks and Sharp Edges**

Several paths return `UnableToLegalize` for vectors, non-integral pointer address spaces, big-endian lowering, atomics in width reduction, unsupported widths, or irregular element counts. Many helpers rely on exact divisibility, power-of-two sizes, byte-sized narrow types, or matching scalar/vector element types.

Some assumptions are visible and important:
- `createResetStateLibcall` assumes default FP state pointer value is `-1`, requiring target custom lowering if false.
- `lowerLoad` says big-endian splitting is not implemented.
- Non-integral pointer address spaces block scalar coercion and some unmerge/extract widening.
- `getNeutralElementForVecReduce` asserts unimplemented for `G_VECREDUCE_FMINIMUM` and `G_VECREDUCE_FMAXIMUM`.
- Tail-call libcall deletion removes following copy/return/debug instructions and uses `LostDebugLocObserver` checkpoints.

**Study Notes**

This chunk is best read as a legalization strategy catalog. The recurring model is: preserve MIR semantics while changing types into legal target-supported forms using generic artifacts that later combines or instruction selection should simplify. For research, pay close attention to where the helper mutates instructions in place under `Observer.changingInstr/changedInstr` versus where it emits replacement MIR and erases the original instruction. The visible file ends mid-`narrowScalarAddSub`, so arithmetic carry-chain narrowing is only partially visible here.

### Chunk 2: `chunk-91113d06dff9-00002-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp`

**Purpose:** This chunk implements many `LegalizerHelper` transformations for LLVM GlobalISel. The visible code rewrites illegal or unsupported generic MIR operations into narrower scalar pieces, simpler generic operations, stack-memory sequences, or target-supported equivalents.

**Important Symbols And Behavior:**

- Narrowing helpers:
  - `narrowScalarMul`, `narrowScalarBasic`, `narrowScalarSelect`, `narrowScalarExt`
  - `narrowScalarExtract`, `narrowScalarInsert`
  - `narrowScalarCTLZ`, `narrowScalarCTTZ`, `narrowScalarCTLS`, `narrowScalarCTPOP`
  - These split wide values with `extractParts`, operate on smaller pieces, and reassemble with `insertParts`, `buildMergeLikeInstr`, or copies.
- Bit count lowering:
  - `lowerBitCount` handles `G_CTLZ`, `G_CTTZ`, `G_CTPOP`, `G_CTLS`.
  - Uses supported-operation checks through `LI.getAction`.
  - Falls back to Hacker’s Delight-style bit tricks for count-leading/trailing/popcount.
- Shift and rotate lowering:
  - `lowerFunnelShift`, `lowerFunnelShiftWithInverse`, `lowerFunnelShiftAsShifts`
  - `lowerRotate`, `lowerRotateWithReverseRotate`
  - Prefer reverse rotates/funnel shifts when legal, otherwise lower to shifts, masks, and ORs.
- Integer/FP conversion lowering:
  - `lowerUITOFP`, `lowerSITOFP`, `lowerFPTOUI`, `lowerFPTOSI`, `lowerFPTOINT_SAT`
  - Includes special paths for `i64 -> f16/f32/f64`, `i1 -> fp`, `f32 -> i64`, and saturated conversions.
  - Uses `APFloat`, `APInt`, target float semantics, and explicit NaN/bounds handling.
- FP truncation and extension:
  - `lowerFPExtAndTruncMem` uses stack temporaries with truncating/extending loads/stores.
  - `lowerFPTRUNC_F64_TO_F16` manually implements f64-to-f16 round-to-nearest-even.
  - `lowerFPTRUNC_F32_TO_BF16` implements bf16 rounding and NaN quieting.
- FP math/min/max:
  - `lowerFPOWI`, `lowerFMODF`, `lowerFMinNumMaxNum`, `lowerFMinimumMaximum`, `lowerFMad`
  - Handles NaN propagation, signed zero rules, canonicalization, and fast-math flags.
- Vector and aggregate operations:
  - `lowerMergeValues`, `lowerUnmergeValues`
  - `lowerExtractInsertVectorElt`
  - `lowerShuffleVector`
  - `lowerVECTOR_COMPRESS`
  - These use scalarization, stack temporaries, element extraction, and vector rebuilding.
- Stack/register intrinsics:
  - `lowerDynStackAlloc`, `getDynStackAllocTargetPtr`
  - `lowerStackSave`, `lowerStackRestore`
  - `lowerReadWriteRegister`
- Arithmetic lowering:
  - `lowerSADDO_SSUBO`, `lowerSADDE`, `lowerSSUBE`
  - `lowerAddSubSatToMinMax`, `lowerAddSubSatToAddoSubo`, `lowerShlSat`
  - `lowerSMULH_UMULH`, `lowerMulfix`
  - `lowerAbsToAddXor`, `lowerAbsToMaxNeg`, `lowerAbsToCNeg`
  - `lowerAbsDiffToSelect`, `lowerAbsDiffToMinMax`
- Bit manipulation:
  - `lowerBswap`
  - `lowerBitreverse`
  - helper `SwapN`
  - `lowerISFPCLASS`
  - `lowerSelect`
- Memory intrinsic lowering:
  - `lowerMemset`, `lowerMemcpyInline`, `lowerMemcpy`, `lowerMemmove`, `lowerMemCpyFamily`
  - helper `findGISelOptimalMemOpLowering`
  - helper `getMemsetValue`
  - Uses target lowering hooks to choose memory operation widths and store limits.

**Dependencies And Integration Points:**

- Heavy use of `MachineIRBuilder` through `MIRBuilder` for creating generic MIR instructions.
- Uses `MachineRegisterInfo` (`MRI`) for register types and virtual register creation.
- Uses legality information via `LI`, target hooks via `TLI`, and memory/layout data through `MachineFunction`, `DataLayout`, `MachineFrameInfo`, and `MachineMemOperand`.
- Uses LLVM utility types and APIs: `LLT`, `APInt`, `APFloat`, `Align`, `TypeSize`, `SmallVector`, `DenseMap`, `CmpInst::Predicate`.
- Integrates with observer notifications when mutating existing instructions in place, e.g. `Observer.changingInstr(MI)` / `Observer.changedInstr(MI)`.
- Most successful lowerings end by erasing the original instruction with `MI.eraseFromParent()` and returning `Legalized`; unsupported cases return `UnableToLegalize`.

**Risks And Edge Cases:**

- Several paths explicitly reject unsupported forms, especially vectors, scalable vectors, non-power-of-two sizes, non-byte-sized elements, non-integral pointers, and irregular scalar widths.
- Some operations assume exact type relationships, such as source size being exactly `2 * NarrowSize`.
- Stack-temporary lowerings for FP/vector/memory operations depend on correct alignment and memory operand metadata.
- NaN, signed zero, saturation bounds, and quiet/signaling NaN behavior are handled carefully but are easy regression areas.
- Memory lowering uses target heuristics and may change stack object alignment; this interacts with stack realignment constraints.
- `lowerExtractInsertVectorElt` has a visible constant-index check `IdxVal <= NumElts`; since vector indices are zero-based, this boundary is worth studying carefully in context.
- Several comments mark incomplete parity with SelectionDAG or TODO/FIXME gaps, especially for vector legalization, dynamic inline memcpy, memmove overlap behavior, and alternative conversion strategies.

**Study Notes:**

- This chunk is a catalog of GlobalISel legalization strategies: split, widen, lower to simpler ops, use stack memory, or defer when target legality does not support the transform.
- `LLT` type manipulation is central: most transforms preserve element counts while changing scalar size, or scalarize vectors into element registers.
- The legality layer is not just a validator; it directly influences which expansion is chosen.
- Many lowerings are deliberately target-neutral but still query target preferences for memory widths, boolean contents, stack behavior, and operation legality.
- For compiler study, useful themes are:
  - how generic MIR encodes multi-result operations,
  - how legalization preserves semantics across type changes,
  - how floating-point edge cases are represented with integer bit operations,
  - how memory intrinsics become typed load/store sequences,
  - how GlobalISel mirrors or partially ports SelectionDAG lowering logic.
