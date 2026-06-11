# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp/chunk-11270b9992f5-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp/chunk-11270b9992f5-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp/chunk-11270b9992f5-00003-of-00004_research.md` |
| 4 | 786432-868002 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp/chunk-11270b9992f5-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-11270b9992f5-00001-of-00004`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp`

This chunk implements a large part of LLVM’s ARM SelectionDAG lowering policy: it declares which IR/DAG operations are legal, custom-lowered, expanded, promoted, or lowered to libcalls for different ARM subtargets, then provides lowering routines for calls, returns, arguments, TLS/global addresses, comparisons, branches, selects, FP/int conversions, atomics, bitcasts, and several ARM/NEON/MVE intrinsics.

Important visible symbols and configuration:
- `ARMTargetLowering::ARMTargetLowering(...)`: central constructor configuring operation actions by subtarget features such as Thumb1/Thumb2, VFP, FP16/BF16, NEON, MVE, DSP, ARMv8.1-M, atomics, divide support, Windows/Darwin/ELF ABI behavior, and execute-only/ROPI/RWPI modes.
- Hidden command-line knobs: `arm-interworking`, `arm-promote-constant`, `arm-promote-constant-max-size`, `arm-promote-constant-max-total`, `mve-max-interleave-factor`, `arm-max-base-updates-to-check`.
- Statistics: `NumTailCalls`, `NumOptimizedImms`, `NumMovwMovt`, `NumLoopByVals`, `NumConstpoolPromoted`.
- Vector setup helpers: `addTypeForNEON`, `addDRTypeForNEON`, `addQRTypeForNEON`, `addMVEVectorTypes`, `setAllExpand`, `addAllExtLoads`.
- ABI/calling convention helpers: `getEffectiveCallingConv`, `CCAssignFnForCall`, `CCAssignFnForReturn`, `LowerCall`, `LowerCallResult`, `LowerReturn`, `LowerFormalArguments`, `HandleByVal`, `StoreByValRegs`, `VarArgStyleRegisters`.
- Address lowering: `LowerGlobalAddress*`, `LowerGlobalTLSAddress*`, `LowerConstantPool`, `LowerBlockAddress`, `promoteToConstantPool`.
- Compare/select/branch lowering: `IntCCToARMCC`, `FPCCToARMCC`, `getARMCmp`, `getVFPCmp`, `LowerSELECT`, `LowerSELECT_CC`, `LowerBRCOND`, `LowerBR_CC`, `LowerBR_JT`.
- FP/environment and conversion lowering: `LowerFP_TO_INT`, `LowerINT_TO_FP`, `LowerFP_TO_INT_SAT`, `LowerFCOPYSIGN`, `LowerGET_ROUNDING`, `LowerSET_ROUNDING`, `LowerSET_FPMODE`, `LowerRESET_FPMODE`.
- ARM-specific DAG nodes used heavily: `ARMISD::CALL`, `TC_RETURN`, `RET_GLUE`, `SERET_GLUE`, `Wrapper`, `WrapperPIC`, `VMOVRRD`, `VMOVDRR`, `CMOV`, `CMP`, `CMPZ`, `CMN`, `BRCOND`, `THREAD_POINTER`, `COPY_STRUCT_BYVAL`, `MEMBARRIER_MCR`, and many NEON/MVE-specific nodes.

Dependencies are mostly LLVM CodeGen, IR, MC, support libraries, ARM target headers, and generated calling convention functions from `ARMCallingConv.h`. The chunk relies on `ARMSubtarget`, `ARMFunctionInfo`, `ARMBaseRegisterInfo`, `ARMConstantPoolValue`, `SelectionDAG`, `CCState`, `CCValAssign`, `MachineFunction`, `MachineFrameInfo`, `TargetLowering`, and ARM register classes/opcodes.

Integration role:
- This file is the bridge between target-independent SelectionDAG operations and ARM-specific machine DAG nodes.
- It defines ABI behavior for argument passing, returns, varargs, byval, tail calls, CMSE secure/non-secure calls, Windows/Darwin/ELF TLS, and global address materialization.
- It controls feature-dependent legality for scalar, FP, NEON, and MVE operations, affecting LegalizeDAG, DAGCombiner, instruction selection, constant islands, and later ARM backend passes.
- It also influences generated ABI/binary behavior through call-preserved masks, stack argument layout, constant pool promotion, TLS models, atomic widths, jump table encoding, and execute-only handling.

Risks and sharp edges:
- The constructor contains dense feature matrices; adding or changing one operation action can affect legalization globally for a subtarget.
- ABI-sensitive code in `LowerCall`, `LowerReturn`, and `LowerFormalArguments` has many special cases: f16/bf16 extension, f64 split into GPR pairs, `v2f64`, byval tail-call temporaries, struct return, varargs save areas, CMSE security extension, and musttail failure paths.
- Endianness is explicitly handled in f64 register splitting/reassembly; mistakes here would produce ABI-incompatible argument or return values.
- Constant-pool promotion is guarded by size/alignment/PIC/user-locality checks; incorrect promotion could duplicate address-significant globals or create invalid relocations.
- TLS lowering is object-format-specific and encodes ABI details directly, especially Darwin descriptors and Windows TEB/TLS index access.
- Tail-call eligibility depends on preserved register masks, stack size reuse, weak linkage behavior, indirect-call scratch register availability, and result compatibility.
- Some comments note known fragility or missing tests, e.g. `v2f64` operation expansion FIXME notes, constant-pool promotion FIXME, CTPOP libcall TODO, and strict FP lowering gaps.
- The chunk ends mid-`LowerCTTZ`, so vector trailing-zero lowering behavior is only partially visible.

Study notes:
- Start with `ARMTargetLowering::ARMTargetLowering` to understand the target feature policy table.
- Then read `LowerFormalArguments`, `LowerCall`, and `LowerReturn` together; they form the ABI implementation loop.
- For comparisons, follow `LowerSELECT_CC`/`LowerBR_CC` into `getARMCmp`, `getVFPCmp`, `IntCCToARMCC`, and `FPCCToARMCC`.
- For address materialization, compare `LowerGlobalAddressELF`, `LowerGlobalAddressDarwin`, and `LowerGlobalAddressWindows`.
- For vector behavior, separate NEON setup from MVE setup; both legalize similar DAG operations but use different register classes and predicate handling.
- Treat `ARMISD::*` nodes as the backend-specific intermediate ABI between generic SelectionDAG and ARM instruction selection.

### Chunk 2: `chunk-11270b9992f5-00002-of-00004`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp`

Partial ARM SelectionDAG lowering implementation. This chunk covers a large middle section of ARM target lowering: vector shifts, vector compares, constants, vector construction/shuffles, MVE predicate vectors, vector divides/reductions, unaligned AEABI memory lowering, Windows-specific division/stack probes, custom node result replacement, and several machine-level custom inserters.

Important symbols and behavior:

- `LowerCTPOP`, `LowerCTTZ`, `LowerShift`, `Expand64BitShift` lower bit operations and shifts using ARM/NEON/MVE-specific nodes such as `ARMISD::VMOVIMM`, `VSHLIMM`, `VSHRsIMM`, `LSLL`, `LSRL`, `ASRL`, `RRX`.
- `LowerVSETCC` maps vector `SETCC` to `ARMISD::VCMP`/`VCMPZ`, handles MVE predicate compare constraints, NEON 64-bit equality via split `i32` compares, FP unordered cases, and `VTST` recognition for `icmp eq/ne (and x, y), 0`.
- `isVMOVModifiedImm` is central for deciding whether splat constants fit NEON/MVE modified-immediate encodings for `VMOV`, `VMVN`, `VORR`, `VBIC`, and MVE-specific VMVN restrictions.
- `LowerConstantFP` avoids literal loads under execute-only mode, prefers VFP immediates, and may materialize FP constants through NEON integer vector immediates plus bitcasts/extracts.
- `LowerBUILD_VECTOR` has many ARM-specific paths: MVE `i1` predicate construction, `VIDUP` detection, modified-immediate vector constants, `VDUP`/`VDUPLANE`, dominant-value splats plus lane inserts, FP trunc/ext reconstruction, shuffle reconstruction, 128-bit splitting, and fallback `ARMISD::BUILD_VECTOR`.
- `ReconstructShuffle` turns build-vectors of `EXTRACT_VECTOR_ELT` into legal vector shuffles when at most two source vectors are involved, inserting `CONCAT_VECTORS`, `EXTRACT_SUBVECTOR`, `VEXT`, and `VECTOR_REG_CAST` as needed.
- Shuffle recognition is extensive: `isVEXTMask`, `isSingletonVEXTMask`, `isVTBLMask`, `isVTRNMask`, `isVUZPMask`, `isVZIPMask`, reverse masks, trunc masks, `VMOVN` masks, perfect-shuffle table emission, and MVE-specific legal shuffle filtering.
- `LowerVECTOR_SHUFFLE` dispatches splats to `VDUP/VDUPLANE`, NEON `VEXT/VREV/VTRN/VUZP/VZIP/VTBL`, MVE `VMOVN/MVETRUNC`, one-off insert/extract shuffles, reverse lowering, and whole-register move based lowering.
- MVE predicate vectors receive special lowering through `PREDICATE_CAST`, `PromoteMVEPredVector`, `LowerVECTOR_SHUFFLE_i1`, `LowerINSERT_VECTOR_ELT_i1`, `LowerEXTRACT_VECTOR_ELT_i1`, `LowerCONCAT_VECTORS_i1`, and `LowerEXTRACT_SUBVECTOR`.
- `LowerTruncate` and `LowerVectorExtend` introduce `ARMISD::MVETRUNC`, `MVESEXT`, and `MVEZEXT` to avoid poor scalar lane extract/insert expansion for common MVE lane-width changes.
- VMULL recognition uses `isSignExtended`, `isZeroExtended`, `SkipExtensionForVMULL`, and `LowerMUL` to turn extended vector multiplies into `VMULLs/VMULLu`; it also rewrites some add/sub extended multiply patterns into multiple VMULLs.
- Vector `SDIV`/`UDIV` for `v4i16`/`v8i8` are approximated through FP conversion, NEON reciprocal estimate/refinement intrinsics, bias adjustments, conversion back, and truncation/saturation.
- Windows-specific lowering includes `LowerWindowsDIVLibCall`, `LowerDIV_Windows`, `ExpandDIV_Windows`, `WIN__DBZCHK`, `EmitLowered__chkstk`, and `EmitLowered__dbzchk`.
- AEABI unaligned memory helpers choose `__aeabi_uread4/8` and `__aeabi_uwrite4/8` for min-size functions when unaligned access is unavailable; otherwise they fall back to byte-expanded loads/stores if target memory access is not allowed.
- `LowerLOAD`/`LowerSTORE` also special-case volatile aligned `i64` loads/stores into `LDRD/STRD`, and MVE predicate loads/stores with endian-sensitive bit manipulation.
- `LowerVecReduce`, `LowerVecReduceF`, and `LowerVecReduceMinMax` lower reductions through MVE reverse/element extraction or NEON pairwise min/max intrinsics.
- `LowerOperation` is the main SelectionDAG dispatcher for all custom lowering cases visible here.
- `ReplaceNodeResults` handles illegal result expansion for reads, bitcasts, 64-bit shifts, div/rem, saturating ops, cycle counter, Windows division, atomic cmpxchg64, long DSP intrinsics, loads/stores, trunc/ext, and FP-to-int saturation.
- Machine custom insertion covers SjLj EH dispatch setup, struct-by-value copies, Windows stack probing/div-by-zero checks, Thumb conditional move expansion, 64-bit conditional branch pseudos, MVE memcpy/memset tail-predicated loop expansion, and KCFI call checks.

Dependencies and integration:

- Depends heavily on LLVM CodeGen SelectionDAG APIs, `EVT/MVT`, `SDValue`, `SDNode`, `SelectionDAG`, `MachineFunction`, `MachineBasicBlock`, `MachineInstrBuilder`, and ARM target-specific enums/classes.
- Uses ARM subtarget feature gates throughout: `hasNEON`, `hasMVEIntegerOps`, `hasMVEFloatOps`, `hasV6T2Ops`, `hasV5TEOps`, `hasDSP`, `hasBaseDSP`, Thumb mode variants, execute-only, unaligned memory support, Windows triple, and min-size.
- Emits target-specific DAG nodes under `ARMISD::*`, target opcodes under `ARM::*`, ARM condition codes, ARM addressing-mode helpers, NEON/MVE intrinsics, RTLIB libcalls, and machine memory operands.
- This code sits between target-independent IR/DAG legalization and ARM instruction selection/custom insertion. Many choices here determine whether later TableGen patterns see compact ARM-specific nodes or generic expanded scalar code.

Risks and sharp edges:

- Many transforms rely on exact DAG shapes, constant lane indices, one-use checks, and legal vector widths. Small canonicalization changes elsewhere can silently disable optimized lowering.
- Predicate-vector lowering is endian-sensitive and uses `PREDICATE_CAST` because hardware predicate storage does not match normal vector bit widths; incorrect casts or lane indexing can miscompile MVE masks.
- Vector division uses approximate FP reciprocal sequences with empirically chosen biases. The comments claim exhaustive testing, but these are precision-sensitive and type-specific.
- `LowerMUL` and VMULL helpers mutate DAG uses for extending loads and replace values; these paths require care around chains, memory operands, and use cycles.
- Custom inserters modify CFGs, successors, PHIs, live-ins, CPSR kills, and EH landing-pad state. Bugs here are likely verifier failures or control-flow miscompiles rather than local instruction selection errors.
- Several paths branch on Thumb1/Thumb2/ARM differences, optional CPSR defs, and code model; regressions may appear only in specific ABI/subtarget combinations.

Study notes:

- Read this chunk as the ARM backend’s “shape recognizer” for profitable ARM/NEON/MVE instructions. The repeated pattern is: detect a legal/cheap target idiom, emit `ARMISD::*`, otherwise return empty `SDValue()` to let generic lowering continue.
- The vector shuffle code is a major subsystem: understand mask recognizers first, then `isShuffleMaskLegal`, then `LowerVECTOR_SHUFFLE`, then `ReconstructShuffle`.
- For MVE, predicate vectors and lane-width trunc/extend are special architectural themes. `PREDICATE_CAST`, `MVETRUNC`, `MVESEXT`, and `MVEZEXT` are key nodes to follow into instruction selection.
- For ABI/binary-tooling relevance, focus on Windows libcalls/dbz checks, AEABI unaligned helpers, SjLj dispatch generation, struct-byval expansion, KCFI checks, and volatile `LDRD/STRD` handling.

### Chunk 3: `chunk-11270b9992f5-00003-of-00004`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp`

This chunk is ARM SelectionDAG lowering and DAG-combine logic. It rewrites generic `ISD::*` DAG patterns into ARM/Thumb/NEON/MVE-specific `ARMISD::*` nodes, plus target legality/profitability hooks for addressing modes, memory ops, FMA, extensions, truncations, and known bits. The view is partial: it begins mid-combine and ends mid-`computeKnownBitsForTargetNode`.

Important symbols and roles:
- `ARMTargetLowering::PerformDAGCombine` is the main dispatcher. It routes opcodes such as `ISD::ADD`, `ISD::MUL`, `ISD::VSELECT`, `ISD::STORE`, `ARMISD::MVESEXT`, `ARMISD::MVETRUNC`, `ARMISD::CMOV`, and many vector reduction nodes to specialized combine helpers.
- MVE combines are prominent: `PerformSELECTCombine`, `PerformVSELECTCombine`, `PerformVSetCCToVCTPCombine`, `PerformVECREDUCE_ADDCombine`, `PerformMVETruncCombine`, `PerformMVEExtCombine`, `PerformVCMPCombine`, and MVE load/store update combines.
- NEON combines include vector shift immediate recognition, `VLD/VST` base-update folding, `VDUP`/`VDUPLANE` load duplication, `VBSP`, `VSRI/VSLI`, vector truncating stores, and fixed-point `VCVT` combines.
- Scalar ARM/Thumb combines include `BFI`, `CMOV`, `CSINC/CSINV/CSNEG`, `CMPZ`, `SMULWB/SMULWT`, constant multiply lowering, shift/mask rewrites, hardware loop lowering, and address-mode legality.

Key configuration gates:
- Feature checks heavily control legality: `hasMVEIntegerOps()`, `hasMVEFloatOps()`, `hasNEON()`, `hasV6Ops()`, `hasV6T2Ops()`, `hasDSP()`, `hasFP64()`, `hasVFP2Base()`, `hasFullFP16()`, `isThumb1Only()`, `isThumb2()`, `isLittle()`, and soft-float flags.
- Many combines are phase-sensitive: several return early before legalization or while called by the legalizer, while `MVETRUNC`/`MVEEXT` intentionally lower to stack traffic only after legalize-DAG if no better pattern was found.
- Endianness matters for vector register casts, lane extraction, `VMOVRRD`, trunc stores, and MVE memory layout.

Major transformations visible:
- Reduction patterns are converted to MVE instructions such as `VADDV*`, `VADDLV*`, `VMLAV*`, `VMLALV*`, `VMINV*`, and `VMAXV*`, including predicated forms and 64-bit `BUILD_PAIR` reconstruction.
- Vector select and compare patterns are canonicalized for MVE predicates, including constant predicate folding, inverted predicate select swapping, `VCMP` to `VCMPZ`, and `xor(vcmp, true)` to opposite condition.
- Saturating min/max idioms become `SSAT`, `USAT`, `VQMOVNs`, or `VQMOVNu`.
- Multiply idioms include scalar constant multiply expansion into shift/add/sub, NEON `VMUL` distribution for multiplier-accumulator forwarding, MVE `VMULL{s,u}`, `VQDMULH`, and SMUL wide-half forms.
- Load/store combines fold base pointer increments into updating NEON/MVE loads/stores, split widening loads and narrowing stores, optimize vector truncating stores, and convert some FP16 stores through integer lanes.
- Addressing hooks validate pre/post-indexed addressing for ARM, Thumb2, Thumb1, and MVE vector modes with alignment and immediate-range constraints.

Dependencies:
- Core LLVM CodeGen DAG APIs: `SelectionDAG`, `SDNode`, `SDValue`, `DAGCombinerInfo`, `LoadSDNode`, `StoreSDNode`, `MemSDNode`, `ShuffleVectorSDNode`, `BuildVectorSDNode`.
- Type and constant utilities: `EVT`, `MVT`, `APInt`, `APFloat`, `KnownBits`, `Align`, `MachineMemOperand`, `MachinePointerInfo`.
- ARM-specific namespaces and enums: `ARMISD`, `ARMCC`, `ARM_AM`, and ARM/NEON/MVE `Intrinsic::*` IDs.
- Memory/address helpers include `BaseIndexOffset`, `DAG.computeKnownBits`, `SimplifyDemandedBits`, `SimplifyDemandedVectorElts`, and chain replacement APIs.

Integration role:
- This code is a target-specific optimization layer between generic LLVM DAG canonicalization/legalization and ARM instruction selection. It shapes the DAG so later tablegen patterns or custom lowering can select efficient ARM, Thumb2, NEON, and MVE instructions.
- It also informs generic optimizers through target hooks such as `isLegalAddressingMode`, `isLegalICmpImmediate`, `isLegalAddImmediate`, `allowsMisalignedMemoryAccesses`, `getOptimalMemOpType`, `isTruncateFree`, `isZExtFree`, and `isFMAFasterThanFMulAndFAdd`.

Risks:
- Many combines depend on exact DAG shapes, one-use checks, chain replacement, and legality timing; changing canonical forms elsewhere can silently disable or misapply them.
- Endianness-sensitive vector casts/extracts are high-risk because `BITCAST` and `VECTOR_REG_CAST` are not equivalent on big-endian targets.
- Base-update folding must avoid dependency cycles; this chunk uses predecessor searches and bounded scanning to reduce that risk.
- Stack fallback lowering for `MVETRUNC`/`MVEEXT` is correctness-oriented but may be expensive if earlier combines fail.
- Immediate/address-mode profitability is target-mode-specific; Thumb1, Thumb2, ARM mode, NEON, and MVE have different constraints.

Study notes:
- Start with `PerformDAGCombine`; it is the map from opcode to helper and gives the best overview.
- Track feature gates before studying a combine. Most helpers are only meaningful for one architecture subset.
- For MVE reductions, follow `PerformVECREDUCE_ADDCombine` and then `PerformADDVecReduce`; they cooperate to form accumulating vector reductions.
- For memory update behavior, study `CombineBaseUpdate`, `TryCombineBaseUpdate`, and `PerformMVEVLDCombine` together.
- For correctness-sensitive vector work, watch `VECTOR_REG_CAST`, endian branches, demanded-lane simplification, and chain replacement.

### Chunk 4: `chunk-11270b9992f5-00004-of-00004`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.cpp`

This chunk implements late ARM SelectionDAG/IR lowering decisions for demanded-bit simplification, inline assembly constraints, division/remainder libcalls, floating-point conversions, memory intrinsics, atomics, interleaved vector accesses, ABI classification, and some ARM-specific target hooks.

Purpose and integration:
- Extends `ARMTargetLowering` with ARM/Thumb/NEON/MVE-specific lowering behavior used by LLVM CodeGen.
- Bridges generic LLVM IR/DAG operations to ARM target nodes, ARM intrinsics, runtime libcalls, register classes, and ABI rules.
- Heavily parameterized by `ARMSubtarget`, so behavior changes across ARM mode, Thumb1/Thumb2, VFP/NEON/MVE, Windows, AEABI, M-class, and optimization level.

Important symbols and behavior:
- `optimizeLogicalImm`, `targetShrinkDemandedConstant`, and `SimplifyDemandedBitsForTargetNode` refine logical immediates and target nodes using demanded bits. They prefer legal ARM/Thumb immediates, Thumb-friendly masks like `0xFF`/`0xFFFF`, and fold `VBICIMM` away when masked bits are not demanded.
- `LowerXConstraint`, `getConstraintType`, `getSingleConstraintMatchWeight`, `getRegForInlineAsmConstraint`, and `LowerAsmOperandForConstraint` implement ARM inline asm constraints and register-class selection for GPR, VFP/NEON scalar/vector registers, CPSR, LR aliasing, and immediate constraints such as `I/J/K/L/M/N/O/j`.
- `LowerDivRem` and `LowerREM` lower div/rem pairs to hardware divide plus multiply/subtract when available, constant i64 expansion when possible, or ABI libcalls such as `SDIVREM_I32`/`UDIVREM_I32`. Windows receives special denominator checking and argument order handling.
- `LowerDYNAMIC_STACKALLOC` is Windows-specific and either adjusts `SP` directly under `no-stack-arg-probe` or emits `ARMISD::WIN__CHKSTK`.
- `LowerFP_EXTEND` and `LowerFP_ROUND` handle missing FP16/FP64 hardware paths through staged conversions or runtime libcalls while preserving strict-FP chain semantics.
- `getTgtMemIntrinsic` maps NEON, MVE, and exclusive load/store intrinsics into `IntrinsicInfo` with memory type, pointer value, alignment, and load/store/volatile flags.
- Atomic hooks emit DMB fences, choose IR expansion strategy for atomic loads/stores/RMW/cmpxchg, and synthesize ARM `ldrex/strex` or acquire/release variants. i64 atomics are marshaled through `{i32,i32}` intrinsics with endian-aware low/high handling.
- Interleaved access hooks validate NEON/MVE vector types and lower recognized shuffle/load/store patterns into `vldN`/`vstN` intrinsics, splitting wider vectors into multiple legal accesses.
- ABI helpers classify homogeneous aggregates for `ARM_AAPCS_VFP`, cap vector argument alignment to stack alignment, define exception result registers, handle split callee-saved-register copies, and finalize max call-frame size.
- Complex deinterleaving support targets MVE, creating `vcaddq`, `vcmulq`, and `vcmlaq` intrinsics for legal vector widths and element types.

Dependencies visible:
- LLVM SelectionDAG APIs: `SDValue`, `SDNode`, `SelectionDAG`, `TargetLoweringOpt`, `KnownBits`, `EVT`, `MVT`.
- ARM target support: `ARMSubtarget`, `ARM_AM`, `ARMISD`, `ARM::...RegClass`, `ARM_MB`, ARM intrinsics.
- LLVM IR APIs: `IRBuilderBase`, `Instruction`, `LoadInst`, `StoreInst`, `AtomicRMWInst`, `AtomicCmpXchgInst`, `ShuffleVectorInst`, `CallBase`, `Module`, `DataLayout`.
- Runtime and ABI infrastructure: `RTLIB`, `CallLoweringInfo`, `ArgListTy`, calling conventions, libcall declarations.

Risks and edge cases:
- Immediate optimization is deliberately conservative for vector modified immediates when decoded element size differs from scalar size; changing this could create subtle demanded-bit bugs.
- Several combines are constrained to avoid infinite DAG-combine loops or interference with other ARM optimizations such as `ubfx`.
- Inline asm constraint handling must match GCC-compatible semantics; small range or register-class mistakes can silently miscompile inline assembly.
- Windows div/rem, stack probing, and security-cookie lowering are ABI-sensitive.
- Atomic lowering depends on subtarget profile and optimization level; comments note `-O0` register allocation hazards with LLSC loops.
- NEON/MVE interleaved lowering assumes specific shuffle masks, alignment, supported element sizes, and vector widths. Pointer vectors require integer-vector conversion.
- i64 exclusive load/store lowering is endian-sensitive because ARM intrinsics expose legal `{i32,i32}` pieces.

Study notes:
- This file is a good example of LLVM target lowering as a mix of legality, profitability, ABI compliance, and machine encoding constraints.
- Follow `Subtarget` predicates carefully; most decisions are not universally ARM-wide.
- Demand-bit combines are late and legality-aware, so their goal is not algebraic simplification alone but selecting encodable ARM immediates.
- The NEON/MVE intrinsic lowering sections show how LLVM converts generic vector shuffle idioms into target-specific multi-register load/store operations.
- Atomic lowering demonstrates the split between IR expansion decisions and explicit intrinsic emission for target-specific load-linked/store-conditional sequences.
