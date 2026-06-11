# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00005-of-00006_research.md` |
| 6 | 1310720-1351982 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp/chunk-91faebd444ad-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-91faebd444ad-00001-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk is the start of LLVM’s AArch64 SelectionDAG lowering implementation. It defines much of `AArch64TargetLowering` setup: legal register classes, operation legalization policy, target DAG combines, custom lowering hooks, and several machine pseudo-instruction expansion helpers.

**Purpose and Integration Role**

- Implements AArch64 target lowering for LLVM CodeGen, especially SelectionDAG legalization and lowering from generic `ISD::*` nodes into AArch64-specific DAG nodes, machine pseudos, or libcalls.
- Bridges LLVM IR/legalized DAG semantics to AArch64 architectural features: GPR/FPR calling registers, NEON, SVE, SME, pointer authentication, atomics, strict FP, vector reductions, masked memory ops, and FP environment control.
- The constructor `AArch64TargetLowering::AArch64TargetLowering` is central: it declares what is `Legal`, `Custom`, `Expand`, `Promote`, or `LibCall` for many scalar/vector value types based on `AArch64Subtarget`.

**Important Symbols and Configuration**

- Command-line toggles:
  - `EnableAArch64ELFLocalDynamicTLSGeneration`
  - `EnableOptimizeLogicalImm`
  - `EnableCombineMGatherIntrinsics`
  - `EnableExtToTBL`
  - `MaxXors`
  - `EnableSVEGISel`
  - `UseFEATCPACodegen`
- ABI/calling convention data:
  - `GPRArgRegs`: `X0`-`X7`
  - `FPRArgRegs`: `Q0`-`Q7`
  - exported through `llvm::AArch64::getGPRArgRegs()` and `getFPRArgRegs()`
- Target value-type helpers:
  - `getPackedSVEVectorVT`
  - `getPromotedVTForPredicate`
  - `isPackedVectorType`
  - `isPackedPredicateType`
  - `isUnpackedType`
- Condition/flag type constants:
  - `CondCodeVT = MVT::i32`
  - `FlagsVT = MVT::i32`
- Major class methods visible:
  - `AArch64TargetLowering` constructor
  - `addTypeForNEON`
  - `addTypeForFixedLengthSVE`
  - `getSetCCResultType`
  - `computeKnownBitsForTargetNode`
  - `ComputeNumSignBitsForTargetNode`
  - `allowsMisalignedMemoryAccesses`
  - `EmitInstrWithCustomInserter`
  - many `Lower*` routines for FP/int/vector/SVE/SME operations

**Dependencies**

This file depends heavily on LLVM CodeGen and AArch64 target internals:

- AArch64 target headers: calling convention, subtarget, register info, machine function info, addressing modes, SME attributes, immediate expansion, perfect shuffle.
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `TargetLowering`, `TargetLoweringOpt`.
- Machine code APIs: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `BuildMI`.
- IR and analysis utilities: intrinsics, attributes, data layout, value tracking, vector utilities.
- AArch64-specific intrinsic IDs from `IntrinsicsAArch64.h`.

**Key Lowering Areas in This Chunk**

- Register-class setup for:
  - scalar GPRs
  - FP/SIMD registers
  - NEON fixed vectors
  - SVE predicate/data registers
  - SME-related predicate/counter handling
- Legalization policies for:
  - branches, selects, comparisons
  - pointer authentication
  - `f128` libcalls/custom lowering
  - FP rounding/conversion
  - atomics and outlined atomics
  - non-temporal 256-bit loads/stores
  - strict FP
  - fixed-length and scalable vectors
  - SVE/SME masked loads, stores, gathers, scatters, reductions, compress, histogram, loop dependence masks
- Custom inserters expand pseudos such as:
  - `F128CSEL`
  - `PROBED_STACKALLOC_DYN`
  - `CHECK_MATCHING_VL_PSEUDO`
  - SME/ZA/ZT load/store/zero pseudos
  - pointer-authentication `PAC`
- FP environment lowering:
  - `LowerGET_ROUNDING`
  - `LowerSET_ROUNDING`
  - `LowerGET_FPMODE`
  - `LowerSET_FPMODE`
  - `LowerRESET_FPMODE`
- Comparison and condition-code conversion:
  - `changeIntCCToAArch64CC`
  - `changeFPCCToAArch64CC`
  - `emitComparison`
  - CCMP/FCCMP conjunction formation helpers

**Notable Algorithms**

- Logical immediate optimization:
  - `targetShrinkDemandedConstant` and `optimizeLogicalImm` rewrite demanded-bit constants so AArch64 logical-immediate encodings can be used.
- CCMP chain formation:
  - `canEmitConjunction`, `emitConjunctionRec`, and `emitConjunction` recognize trees of `AND`/`OR`/`SETCC` and lower them into conditional compare sequences.
- Vector multiply lowering:
  - detects widening multiply forms for `SMULL`/`UMULL`
  - handles multiply-by-special-constant as shift/add/sub for some vector cases.
- BF16 conversion handling:
  - includes careful rounding/sticky-bit paths for integer-to-`bf16`, and manual BF16 FP rounding when hardware support is unavailable.
- SVE predicate bitcasts:
  - `getSVEPredicateBitCast` preserves inactive-lane correctness by zeroing newly introduced predicate lanes unless known zero by construction.

**Risks and Fragile Areas**

- Feature gating is dense. Many legality decisions depend on subtle combinations of `hasSVE`, `hasSVE2`, `hasSME`, streaming mode, `hasBF16`, `hasFullFP16`, `hasLSE`, `hasLSFE`, `hasLSE128`, and fixed-length SVE preferences.
- Type legality is highly sensitive. Incorrect `Legal`/`Custom`/`Expand` choices can create invalid DAGs, missed combines, or instruction selection failures.
- Predicate and unpacked SVE vector handling is risky because conceptual element layout may not match physical register layout.
- Strict FP paths need chain preservation; several routines distinguish strict and non-strict opcodes.
- Machine pseudo expansion mutates CFG and live-ins, especially `EmitF128CSEL` and `EmitCheckMatchingVL`; mistakes can break PHIs, flags liveness, or verifier invariants.
- Pointer-auth discriminator folding relies on recognizing specific machine instruction shapes such as `MOVKXi` and immediate moves.
- The file contains comments noting current limitations/FIXMEs around TLS relocations, `f128` min/max, strict vector comparisons, SVE GlobalISel fallback, and fixed-length SVE support breadth.

**Study Notes**

- Start with the constructor: it is the policy map for all later lowering behavior.
- Track subtarget predicates before reading any lowering routine; most behavior is conditional on CPU/architecture features.
- Learn the distinction between:
  - generic `ISD::*` nodes
  - AArch64-specific `AArch64ISD::*` nodes
  - final machine opcodes/pseudos in `AArch64::*`
- For SVE code, pay attention to packed vs unpacked vector types and predicate lane zeroing.
- For custom inserters, study CFG edits and operand conventions rather than only emitted opcodes.
- For FP conversion code, check scalar/vector/scalable and strict/non-strict cases separately; they often follow different legality paths.

### Chunk 2: `chunk-91faebd444ad-00002-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk is AArch64 SelectionDAG lowering code. It maps LLVM IR intrinsics and generic ISD nodes into AArch64-specific DAG nodes, with heavy coverage for NEON, SVE, SME, TLS, pointer authentication, calling conventions, tail calls, vector legalization, and ABI-sensitive argument/return handling.

Important lowering entry points visible here include `LowerOperation`, `LowerINTRINSIC_W_CHAIN`, `LowerINTRINSIC_WO_CHAIN`, `LowerLOAD`, `LowerSTORE`, `LowerMLOAD`, `LowerMGATHER`, `LowerMSCATTER`, `LowerCall`, `LowerFormalArguments`, `LowerReturn`, `LowerGlobalAddress`, `LowerGlobalTLSAddress`, `LowerPtrAuthGlobalAddress`, `LowerBR_CC`, `LowerSETCC`, `LowerSELECT`, and `LowerSELECT_CC`. `LowerOperation` is the central dispatcher from generic DAG opcodes to target-specific lowering routines.

The intrinsic lowering section handles many AArch64 architectural features: NEON saturating/narrowing arithmetic, polynomial multiply, dot product, SVE predicate conversions, SVE/SME count and streaming-mode intrinsics, vector table/zip/uzp/trn/splice operations, predicated FP operations, and loop-dependence masks. Many intrinsics are translated either to generic ISD nodes when profitable, such as `ISD::ABS`, `ISD::CLMUL`, `ISD::SMAX`, or to `AArch64ISD::*` nodes when target instruction selection needs target-specific forms.

Vector lowering is a major theme. Fixed-length vectors may be converted to scalable SVE containers through helpers such as `getContainerForFixedLengthVector`, `convertToScalableVector`, `convertFromScalableVector`, and `convertFixedMaskToScalableVector`. `useSVEForFixedLengthVectorVT` gates this behavior based on vector type, NEON override, subtarget SVE availability, configured fixed-length SVE use, minimum SVE vector size, and power-of-two vector shape. Gather/scatter and masked loads explicitly rewrite fixed vectors to scalable equivalents when SVE is selected.

Memory lowering includes several ABI and codegen-sensitive paths. `LowerSTORE` handles non-temporal stores via `LowerNTStore`, vector misalignment scalarization, special truncating `v4i16 -> v4i8` stores, volatile `i128` stores through `LowerStore128`, and LS64 `i64x8` decomposition. `LowerLOAD` mirrors LS64 loads and uses `tryLowerSmallVectorExtLoad` to avoid inefficient scalarization of small vector extending loads. Non-temporal store legality is coordinated with AArch64 instruction definitions and only supports little-endian cases shown here.

Calling convention code is ABI-critical. `CCAssignFnForCall` and `CCAssignFnForReturn` select assignment functions for AAPCS, Darwin PCS, Win64, Arm64EC, GHC, Swift, Tail, Preserve*, SVE vector call, SME support routines, and CFGuard. `LowerFormalArguments`, `LowerCall`, `LowerCallResult`, and `LowerReturn` implement live-in/live-out register copies, stack argument loads/stores, varargs save areas, musttail forwarding, sret handling, byval handling, indirect scalable-vector argument passing, and Windows/Arm64EC-specific stack behavior.

SME streaming mode and ZA/ZT0 state are deeply integrated. `changeStreamingMode`, `lowerEHPadEntry`, and call/return lowering insert `SMSTART`, `SMSTOP`, conditional streaming transitions, vector-length checks, ZA save markers, and coalescer barriers around FPR/vector values. `AdjustInstrPostInstrSelection` later removes artificial implicit GPR defs from SM state changes and adds implicit `VG`/`FPMR` effects where streaming mode changes can alter vector length or FP mode.

TLS lowering covers Darwin, ELF, and Windows. Darwin TLS uses TLV descriptor loads and an indirect call, optionally authenticated for `ptrauth-calls`. ELF TLS supports local exec, initial exec, local dynamic, and general dynamic models using target relocation flags and `TLSDESC_CALLSEQ`/`TLSDESC_AUTH_CALLSEQ`. Windows TLS lowers through `X18` TEB access, `_tls_index`, TLS array lookup, and section-relative offsets.

Pointer authentication lowering is visible in `LowerPtrAuthGlobalAddress`. It validates PAC key/discriminator ranges, supports only MachO/ELF in this path, classifies whether a GOT load is needed, folds offsets into target global addresses, and chooses between `MOVaddrPAC`, `LOADgotPAC`, and `LOADauthptrstatic` for extern weak references.

Branch/select lowering is optimized for AArch64 idioms. `LowerBR_CC` emits `CBZ/CBNZ`, `TBZ/TBNZ`, Armv9.6 `CB`, or flag-setting compare plus `BRCOND` depending on constants, sign-bit tests, overflow results, speculative load hardening, and condition shape. `LowerSETCC` and `LowerSELECT_CC` aggressively form `CSEL`, `CSINC`, `CSINV`, and `CSNEG`, optimize boolean zero/nonzero cases, handle strict FP comparisons, soften `f128`, and sometimes use vector compare masks when values are already headed into SIMD contexts.

Key dependencies visible in this chunk include LLVM SelectionDAG classes (`SelectionDAG`, `SDValue`, `SDNode`, `LoadSDNode`, `StoreSDNode`, `MaskedGatherSDNode`, `CCState`, `CCValAssign`), AArch64 target metadata (`AArch64ISD`, `AArch64::` registers/opcodes, `AArch64Subtarget`, `AArch64FunctionInfo`, `AArch64RegisterInfo`, `AArch64II` relocation flags), LLVM IR constructs (`Intrinsic`, `CallingConv`, `Function`, `GlobalValue`, `Attribute`), and ABI/runtime helpers (`RTLIB`, `SMEAttrs`, `SMECallAttrs`, TLS model handling).

Risks and study points: this code is highly sensitive to ABI contracts, legalization result counts, chain/glue ordering, scalable-vector stack layout, target feature predicates, endianness, pointer-size address spaces, and call-preserved masks. Small changes can silently affect instruction selection, tail-call legality, varargs layout, SME mode correctness, or linker relaxation sequences. Study this chunk with attention to how each lowering preserves chain/glue dependencies, how fixed-length vectors are promoted into SVE containers, and where comments explicitly state coordination with TableGen instruction patterns or ABI documents.

### Chunk 3: `chunk-91faebd444ad-00003-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk implements a large part of AArch64 SelectionDAG lowering: ABI-specific lowering, inline assembly constraint handling, NEON/SVE vector lowering, memory intrinsic metadata, interleaved load/store lowering, stack allocation probing, and target cost/legalization hooks.

**Purpose**

The code converts target-independent DAG/IR operations into AArch64-specific DAG nodes, intrinsics, or legality decisions. It is especially focused on:

- Address materialization for constant pools and block addresses.
- Varargs lowering for Darwin, Windows/Arm64EC, and AAPCS.
- Return/frame address builtins and pointer authentication cleanup.
- Inline assembly register/immediate/flag constraints.
- NEON and SVE vector shuffles, build vectors, splats, extracts/inserts, reductions, shifts, divs, and constants.
- Memory operation type selection and interleaved load/store intrinsic formation.
- Target legality/profitability hooks used by DAG combine, IR transforms, and instruction selection.

**Important Symbols And Configuration**

- `LowerConstantPool`, `LowerBlockAddress`: choose `getAddr`, `getAddrTiny`, `getAddrLarge`, or GOT/PAC-aware forms depending on code model, PIC, Mach-O, and pointer-auth settings.
- `LowerDarwin_VASTART`, `LowerWin64_VASTART`, `LowerAAPCS_VASTART`, `LowerVACOPY`, `LowerVAARG`: encode platform-specific `va_list` layout and vararg state initialization.
- `LowerRETURNADDR`, `LowerFRAMEADDR`, `LowerADDROFRETURNADDR`: expose frame/return address with frame-info side effects and PAC stripping via `XPACI`/`XPACLRI`.
- Inline asm helpers:
  - `getConstraintType`
  - `getSingleConstraintMatchWeight`
  - `getRegForInlineAsmConstraint`
  - `LowerAsmOperandForConstraint`
  - `LowerAsmOutputForConstraint`
  - SVE/SME-specific parsing for `{zN}`, `{pN}`, `{pnN}`, `{za}`, `{zt0}`, `Uph`, `Upl`, `Upa`, `Uci`, `Ucj`, and `@cc` flag outputs.
- Vector lowering:
  - `LowerVECTOR_SHUFFLE`, `ReconstructShuffle`, `GenerateTBL`, `GeneratePerfectShuffle`
  - `LowerBUILD_VECTOR`, `ConstantBuildVector`, SIMD immediate helpers
  - `LowerINSERT_VECTOR_ELT`, `LowerEXTRACT_VECTOR_ELT`, `LowerINSERT_SUBVECTOR`, `LowerEXTRACT_SUBVECTOR`
  - `LowerVSETCC`, `LowerVECREDUCE`, `LowerVectorSRA_SRL_SHL`, `LowerDIV`
- SVE/fixed-length interaction:
  - `useSVEForFixedLengthVectorVT`
  - `LowerFixedLengthBuildVectorToSVE`
  - `LowerFixedLengthVECTOR_SHUFFLEToSVE`
  - scalable predicate promotion and packed SVE container handling.
- Memory and intrinsic hooks:
  - `getTgtMemIntrinsic`
  - `getOptimalMemOpType`
  - `findOptimalMemOpLowering`
  - `lowerInterleavedLoad`
  - `lowerInterleavedStore`
  - `lowerDeinterleaveIntrinsicToLoad`
  - `lowerInterleaveIntrinsicToStore`
- Profitability/legal hooks:
  - `isFPImmLegal`
  - `isLegalAddressingMode`
  - `isLegalAddImmediate`
  - `isLegalAddScalableImmediate`
  - `isFMAFasterThanFMulAndFAdd`
  - `isDesirableToCommuteWithShift`

**Dependencies**

This code depends heavily on LLVM CodeGen infrastructure:

- `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `MVT`, `SDLoc`.
- AArch64 target definitions: `AArch64ISD`, `AArch64::`, `AArch64_AM`, `AArch64_IMM`, `AArch64CC`, `AArch64Subtarget`, `AArch64RegisterInfo`.
- IR-layer helpers for some transforms: `IRBuilder`, `Intrinsic`, `FixedVectorType`, `ScalableVectorType`, `LoadInst`, `StoreInst`, `ShuffleVectorInst`.
- ABI/function state: `MachineFunction`, `MachineFrameInfo`, `AArch64FunctionInfo`.
- Generated register matcher include: `AArch64GenAsmMatcher.inc`.

**Integration Role**

This file is central glue between LLVM IR/SelectionDAG and AArch64 machine instruction selection. Many nodes returned here are target-specific DAG opcodes that later TableGen patterns or custom instruction selectors turn into actual instructions. The inline asm code affects frontend compatibility and register allocation constraints. The memory intrinsic and interleaving routines run before final codegen to replace generic IR idioms with AArch64 NEON/SVE intrinsics such as `ld2`, `st3`, `tbl`, and related structured operations.

**Risks**

- ABI correctness is fragile in varargs lowering; offsets, pointer size, ILP32 handling, Darwin/Windows/AAPCS differences, and Arm64EC `x4` behavior must match platform ABI exactly.
- Vector shuffle lowering has many pattern recognizers; incorrect masks can silently produce wrong lane ordering, especially with endian-sensitive paths and undef/poison lanes.
- SVE fixed-length lowering has many legality gates. Incorrect `useSVEForFixedLengthVectorVT` decisions could produce illegal scalable operations or miss NEON paths.
- Inline asm constraints are user-visible ABI/toolchain behavior. Register class selection mistakes can reject valid asm, accept invalid asm, or allocate registers with wrong size/class.
- PAC handling in return/block address paths must preserve security semantics while still working on targets without architectural PAC support.
- IR rewriting helpers such as `optimizeExtendOrTruncateConversion` directly replace and erase instructions; profitability guards are important because `tbl` materialization can increase code size.
- Memory intrinsic metadata must correctly describe load/store size, alignment, volatility, and temporal flags or later scheduling/aliasing decisions may be wrong.

**Study Notes**

Read this chunk as several independent lowering clusters rather than one linear algorithm. The vector section is the densest: it first tries cheap canonical forms such as `DUP`, `REV`, `EXT`, `ZIP`, `UZP`, `TRN`, `INS`, widened masks, and perfect shuffles, then falls back to `TBL`. For constants, it prefers AArch64 AdvSIMD modified immediates, then SVE splats, then fallback materialization.

For ABI work, compare the three `Lower*_VASTART` variants: Darwin stores one pointer, Windows chooses GPR-save or stack state with Arm64EC special handling, and AAPCS writes the full five-field `va_list`. For inline asm, trace from constraint parsing to register class selection to operand lowering; that explains how LLVM maps textual constraints into AArch64 physical or virtual register requirements.

### Chunk 4: `chunk-91faebd444ad-00004-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk is a dense set of AArch64 SelectionDAG lowering and DAG-combine routines. Its purpose is to recognize target-friendly DAG shapes and rewrite generic LLVM ISD nodes, AArch64 intrinsics, vector patterns, reductions, loads/stores, and compares into AArch64-specific nodes that instruction selection can map to efficient NEON, SVE, SME, and scalar instructions.

Important symbols include many `perform*Combine` helpers: `performVecReduceAddCombine`, `performMulCombine`, `performANDCombine`, `performAddSubCombine`, `performIntrinsicCombine`, `performLOADCombine`, `splitStores`, `performUzpCombine`, `performExtendCombine`, and `performExtractVectorEltCombine`. These are pattern matchers over `SDNode`/`SDValue` graphs and usually return either a replacement `SDValue` or empty `SDValue()` when the pattern is not profitable or legal. Several helpers build target nodes from `AArch64ISD`, including `UDOT`, `SDOT`, `USDOT`, `UADDLP`, `UADDV`, `SADDV`, `PTEST`, `SETCC_MERGE_ZERO`, `LD1_MERGE_ZERO`, `ST1_PRED`, `UZP1`, `ZIP1`, `REV*`, `CSEL`, `CSINC`, `SBC`, and `RDSVL`.

The chunk is heavily dependent on LLVM CodeGen SelectionDAG APIs: `SelectionDAG`, `TargetLowering::DAGCombinerInfo`, `EVT/MVT`, `SDLoc`, `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `BuildVectorSDNode`, `ShuffleVectorSDNode`, `KnownBits`, and `APInt`. It also depends on AArch64 target metadata and helpers from the surrounding file, especially `AArch64Subtarget`, feature predicates like `hasNEON`, `hasSVE`, `hasSVE2`, `hasSVE2p1`, `hasSME2`, `hasDotProd`, `hasMatMulInt8`, `hasFullFP16`, `isStreaming`, and utility routines such as `getCondCode`, `getAArch64Cmp`, `isAllActivePredicate`, `getPTrue`, `convertToScalableVector`, and `tryAdvSIMDModImm*`.

A major integration role is late DAG canonicalization for instruction selection. Many combines deliberately wait until after legalization using `DCI.isBeforeLegalizeOps()` or `DCI.isAfterLegalizeDAG()` because they rely on legal vector widths, target-specific node legality, or known lowering forms. Examples include scalarizing/extracting vector loads, folding SVE predicate tests to `PTEST`, turning reductions into `cntp`/`uaddv`/dot-product forms, replacing NEON intrinsics with target nodes, and reshaping concat/truncate/uzp patterns so TableGen patterns can select narrowing or high-half instructions.

Vector optimization is the dominant theme. The code recognizes reductions, dot products, pairwise adds, absolute differences, boolean-vector bitmasks, fixed/scalable vector extracts, deinterleave shuffles, truncating `UZP1` patterns, and rounding-shift narrowing patterns. It contains NEON-specific transforms for `UADDLP`, `UDOT/SDOT/USDOT`, `SQDMULH`, `FCVTXN`, `DUPLANE`, `REV`, `ZIP`, `UZP`, and scalar-to-vector rewrites; SVE-specific transforms for `whilelo_x2`, predicate `cntp`, reductions, predicated arithmetic, `PTEST`, `LD1/ST1` container types, unpack/load folding, and scalable narrowing.

Scalar arithmetic combines focus on producing AArch64 condition-code and multiply-add friendly forms. Examples include power-of-two signed division/remainder lowering, multiplication by constants into shift/add/sub sequences, `setcc + add` to `CSEL/CSINC`, boolean conjunction/disjunction of `CSEL` into `CCMP/CCMN`, `SUB` with borrow into `SBC`, `ADC` to `CSINC`, and preserving opportunities for `madd`, `msub`, `umsubl`, `mla`, and `mls`.

Memory-related routines optimize loads and stores based on alignment, address-space, and architecture behavior. Visible examples include top-byte-ignore demanded-bits simplification, pointer address-space casts for `PTR64/PTR32`, custom `<3 x i8>` load/store lowering, non-temporal load splitting into 256-bit chunks, vector zero/splat store scalarization, trunc-store-of-extend folding, SVE LD/ST intrinsic combines, and post-increment `LD1` lane/replicate formation.

Risks are mostly legality and profitability risks. Many patterns require exact type shapes, one-use constraints, endian assumptions, non-volatile memory, simple loads/stores, legal vector types, or specific subtarget features. Incorrect matching could change semantics for signed zero, strict FP, volatile/indexed memory, predicate inactive lanes, scalable-vector element counts, carry flag conditions, or memory ordering. Several combines intentionally avoid before-legalize phases or scalable/fixed vector mixing to prevent illegal DAGs or combine loops.

Study notes: read these routines as local peephole rewrites, not as general lowering rules. The most important things to track are the input DAG pattern, legality gates, subtarget feature gates, one-use/profitability checks, and the exact replacement node sequence. For tests, each combine generally needs IR/llc coverage that checks the intended AArch64 instruction appears and that rejected edge cases do not regress, especially around SVE availability, endianness, volatile loads/stores, strict FP, signed zero, and vector width boundaries.

### Chunk 5: `chunk-91faebd444ad-00005-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk is a dense AArch64 SelectionDAG lowering and DAG-combine region. Its purpose is to recognize target-specific DAG patterns and rewrite them into cheaper AArch64, NEON, SVE, SME, LSE, and atomic forms before or during legalization.

Important symbols include `AArch64TargetLowering::PerformDAGCombine`, which is the main dispatch table for many `ISD::*` and `AArch64ISD::*` opcodes, plus custom result legalization through `ReplaceNodeResults`. The helper combines cover stores, masked stores, masked gather/scatter/histogram nodes, condition/branch folding, `CSEL`, `SETCC`, vector selects, reductions, DUP/DUPLANE, SVE gather/scatter intrinsic lowering, fixed-length-vector-to-SVE conversion, and 128-bit atomic lowering.

Key target features/configuration checked throughout include `hasSVE2`, `hasSME`, `hasSME2`, `hasSVE2p1`, `hasLSE`, `hasLSE128`, `hasLSE2`, `hasRCPC3`, `hasCSSC`, `hasFullFP16`, `hasFPARMv8`, `outlineAtomics`, `isNeonAvailable`, endianness, Windows/MSVC environment, Darwin/MachO, Android, Fuchsia, min/max SVE vector size, and optimization level. These feature gates determine whether code is lowered to SVE/SME intrinsics, NEON post-index forms, LSE atomics, CAS loops, LL/SC loops, TLS stack guard loads, or default/common legalization.

The dependencies are LLVM codegen internals: `SelectionDAG`, `SDNode`, `SDValue`, `EVT/MVT`, `MachineFunction`, `MachineMemOperand`, `MachineSDNode`, `TargetLowering`, `Intrinsic::ID`, `AtomicOrdering`, `IRBuilderBase`, and AArch64-specific namespaces/classes such as `AArch64ISD`, `AArch64CC`, `AArch64Subtarget`, `AArch64TargetLowering`, `AArch64SysReg`, `AArch64SVEPredPattern`, and AArch64 register/opcode enums.

Integration role: this code bridges generic LLVM IR/DAG operations to AArch64-specific instruction forms. Examples include folding `BRCOND` compare-with-zero into `CBZ/CBNZ`, folding bit tests into `TBZ/TBNZ`, converting NEON load/store intrinsics to post-index forms, mapping SVE ACLE gather/scatter/prefetch intrinsics to internal AArch64ISD nodes, rewriting fixed-length wide vectors through scalable SVE containers, and expanding 128-bit atomics into CASP/LSE128/LLSC-compatible forms.

Risk areas are mostly correctness-sensitive pattern rewrites. Many combines rely on exact opcode shapes, one-use checks, legal type checks, constant masks, predicate lane activity, address mode immediates, and feature availability. Incorrect transforms could change flags, predicate inactive lanes, memory ordering, endian lane order, address calculation, or atomic semantics. The maskless compare logic in `isEquivalentMaskless` is especially subtle: it encodes hand-derived equivalence conditions for removing masks before comparisons. Atomic code is also high-risk because it changes expansion strategy based on ordering, alignment, subtarget features, and optimization level.

Study notes: read this chunk as late-stage target lowering rather than general optimization. Track each combine by three questions: when it runs (`isBeforeLegalize`, `isAfterLegalizeDAG`, etc.), what exact DAG shape it matches, and what target instruction family it enables. The fixed-length-vector helpers establish a recurring pattern: insert fixed vectors into legal scalable SVE containers, operate under generated predicates, then extract back. The atomic helpers show the ABI/register-pair implications of making illegal `i128` operations appear as legal machine instructions.

### Chunk 6: `chunk-91faebd444ad-00006-of-00006`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk implements late SelectionDAG lowering and target hooks for AArch64, mostly around SVE/SVE2 fixed-length vector support, vector shuffles, complex arithmetic lowering, calling convention breakdown, and target-specific DAG simplifications.

**Purpose and role:**  
The code bridges generic LLVM DAG operations into AArch64-specific DAG nodes and intrinsics. It is part of instruction selection lowering, deciding when generic vector operations can become SVE/NEON/AArch64ISD operations, and when fixed-length vectors should be converted through scalable SVE containers.

**Important symbols and behavior:**

- `LowerPARTIAL_REDUCE_MLA` lowers partial dot-product-style multiply-accumulate reductions. Special-cases `v2i32/v16i8`, converts fixed vectors to scalable containers when SVE is preferred, and handles `i8 -> i32 -> i64` accumulation using `SADDWB/UADDWB` and `SADDWT/UADDWT` when SVE2 or streaming SVE is available.
- `LowerGET_ACTIVE_LANE_MASK` lowers fixed-length lane masks through scalable SVE `GET_ACTIVE_LANE_MASK`, then sign-extends and extracts the fixed subvector.
- `LowerFixedLengthFPToIntToSVE` lowers fixed-length vector FP-to-int conversions using SVE `FCVTZS_MERGE_PASSTHRU` or `FCVTZU_MERGE_PASSTHRU`, with separate paths for widening and truncating result types.
- `GenerateFixedLengthSVETBL` builds SVE `tbl`/`tbl2` lowering for fixed-length shuffles. It carefully accounts for minimum and maximum SVE vector sizes, element width, single-source vs two-source masks, runtime VL adjustment, and unsupported cases such as ambiguous 8-bit indexing with variable SVE length.
- `LowerFixedLengthVECTOR_SHUFFLEToSVE` recognizes common shuffle masks and maps them to cheaper SVE/AArch64 nodes before falling back to TBL: splats, `EXT` tail insert via `INSR`, `REV`, `ZIP`, `TRN`, `UZP`, vector reverse, and SVE2.1/SME2.1 `dup_laneq`.
- `getSVESafeBitCast` performs legal scalable vector bitcasts, using packed SVE vector types and special big-endian handling via integer bitcasts, byte swaps, and `AArch64ISD::NVCAST`.
- `SimplifyDemandedBitsForTargetNode` performs target-specific demanded-bit combines for `VSHL(VLSHR x, n), n`, `BICi`, and SVE count intrinsics.
- `canCreateUndefOrPoisonForTargetNode` blocks undef/poison creation for several target constant and shift nodes.
- `isTargetCanonicalConstantNode` marks AArch64 constant-like nodes as canonical, including several `MOVI/MVNI/DUP` forms and selected `FNEG`/`EXTRACT_SUBVECTOR` cases.
- `isComplexDeinterleavingSupported`, `isComplexDeinterleavingOperationSupported`, and `createComplexDeinterleavingIR` expose target support for complex operations and generate NEON/SVE intrinsics such as `fcmla`, `fcadd`, `cdot`, `vcmla`, and `vcadd`.
- Calling-convention hooks preserve ABI behavior for fixed-length SVE vectors by breaking wide vectors into NEON-sized register chunks rather than introducing a new ABI.
- Smaller hooks include `preferScalarizeSplat`, `getMinimumJumpTableEntries`, `hasInlineStackProbe`, `isTypeDesirableForOp`, `shouldPreservePtrArith`, and `LowerFCANONICALIZE`.

**Dependencies and configuration:**  
The logic depends heavily on `Subtarget` feature predicates: `hasSVE`, `hasSVE2`, `hasSVE2p1`, `hasSME2p1`, `isStreamingSVEAvailable`, `isSVEorStreamingSVEAvailable`, `isNeonAvailable`, `hasComplxNum`, `hasFullFP16`, `useSVEForFixedLengthVectors`, target endianness, target Windows status, CPA support, and min/max SVE vector sizes. It also relies on LLVM SelectionDAG APIs, `EVT/MVT`, `ElementCount`, `MachineMemOperand`, `Intrinsic::aarch64_*`, and many `AArch64ISD::*` target nodes.

**Integration role:**  
This code sits at the target-lowering boundary: generic IR/DAG vector operations are transformed into AArch64-specific DAG nodes or target intrinsics that later instruction selection can match to machine instructions. It also influences ABI lowering for function arguments/returns and mid-level optimization decisions through demanded-bits and canonical-constant hooks.

**Risks and edge cases:**  
The most delicate areas are fixed-length-to-scalable conversions, vector shuffle legality under unknown SVE vector length, big-endian scalable bitcasts, and ABI-preserving vector breakdown. Several paths intentionally bail out with empty `SDValue()` when legality is uncertain. Incorrect assumptions about SVE min/max size, element index width, or packed/unpacked scalable layout could silently produce wrong-lane results.

**Study notes:**  
Read this chunk as a collection of legality-preserving rewrites. Many transforms are only valid when indices are relative to the beginning of a fixed vector, or when the exact SVE register size is known. The recurring pattern is: convert fixed vector to scalable container, apply an SVE operation under a predicate or target intrinsic, then extract/convert back to the fixed-length type.
