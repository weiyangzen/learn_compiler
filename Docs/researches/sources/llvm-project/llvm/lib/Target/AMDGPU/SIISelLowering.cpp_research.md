# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp/chunk-ce77de29dd75-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp/chunk-ce77de29dd75-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp/chunk-ce77de29dd75-00003-of-00004_research.md` |
| 4 | 786432-806282 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp/chunk-ce77de29dd75-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ce77de29dd75-00001-of-00004`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

**Purpose:** Implements a large part of AMDGPU SI/GCN SelectionDAG lowering. This chunk covers target lowering construction, operation legality/promote/custom rules, memory intrinsic metadata, calling convention argument/return lowering, call lowering including tail calls and chain calls, stack/fpenv lowering, special input register allocation, and the beginning of pseudo-instruction expansion for indirect registers and wave reductions.

**Important symbols/configuration:**
- `SITargetLowering::SITargetLowering`: central target setup. Registers legal classes for scalar/vector integer and FP types, then configures `ISD::*` operation actions as `Legal`, `Custom`, `Promote`, or `Expand` based heavily on `GCNSubtarget` feature predicates.
- Command-line options:
  - `amdgpu-disable-loop-alignment`
  - `amdgpu-use-divergent-register-indexing`
- Denormal helpers:
  - `denormalModeIsFlushAllF32`
  - `denormalModeIsFlushAllF64F16`
- ABI/calling convention methods:
  - `getRegisterTypeForCallingConv`
  - `getNumRegistersForCallingConv`
  - `getVectorTypeBreakdownForCallingConv`
  - `LowerFormalArguments`
  - `LowerReturn`
  - `LowerCall`
  - `LowerCallResult`
  - `CanLowerReturn`
- Kernel/special input allocation:
  - `allocateSpecialEntryInputVGPRs`
  - `allocateSpecialInputVGPRs`
  - `allocateSpecialInputVGPRsFixed`
  - `allocateSpecialInputSGPRs`
  - `allocateHSAUserSGPRs`
  - `allocatePreloadKernArgSGPRs`
  - `allocateSystemSGPRs`
  - `reservePrivateMemoryRegs`
- Memory/intrinsic handling:
  - `getTgtMemIntrinsic`
  - `getAddrModeArguments`
  - `isLegalAddressingMode`
  - `allowsMisalignedMemoryAccessesImpl`
  - `getOptimalMemOpType`
- Lowering helpers:
  - `lowerKernArgParameterPtr`
  - `lowerKernargMemParameter`
  - `convertArgType`
  - `convertABITypeToValueType`
  - `LowerDYNAMIC_STACKALLOC`
  - `LowerSTACKSAVE`
  - `lowerGET_ROUNDING`
  - `lowerSET_ROUNDING`
  - `lowerGET_FPENV`
  - `lowerSET_FPENV`
  - `lowerPREFETCH`
  - `lowerFP_EXTEND`
- Machine-instruction expansion helpers visible here:
  - `splitKillBlock`
  - `splitBlockForLoop`
  - `emitGWSMemViolTestLoop`
  - `emitIndirectSrc`
  - `emitIndirectDst`
  - `expand64BitScalarArithmetic`
  - `expand64BitV_CNDMASK`
  - `lowerWaveReduce` begins but chunk ends mid-implementation.

**Dependencies:** This code depends on AMDGPU backend classes and generated register/instruction definitions: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `AMDGPUFunctionArgInfo`, `AMDGPUAS`, `AMDGPUISD`, `AMDGPU::` register/opcode constants, and intrinsic tables such as `AMDGPU::lookupRsrcIntrinsic`. It also uses LLVM SelectionDAG, calling convention, machine function, memory operand, IR intrinsic, and diagnostic infrastructure.

**Integration role:** This is a core bridge between LLVM IR/SelectionDAG and AMDGPU machine code. It declares what DAG operations are legal or need custom lowering for the SI/GCN target, maps ABI values to physical SGPR/VGPR inputs, models target memory effects for intrinsics, validates addressing modes, and emits target-specific DAG or machine-node sequences for calls, returns, stack operations, floating-point environment access, and special pseudo expansion.

**Risks and sharp edges:**
- The constructor contains many feature-gated legality rules; small changes can affect legalization globally across scalar/vector, f16/bf16/f32/f64, atomics, intrinsics, and memory ops.
- ABI handling is tightly coupled to calling conventions, register allocation order, preloaded kernel args, architected SGPRs, packed workitem IDs, and hidden kernel arguments.
- Memory intrinsic modeling is manually maintained and must match intrinsic argument layouts, volatility/cache-policy operands, address spaces, and memory widths.
- Misaligned memory access legality is hardware-generation and address-space sensitive; incorrect answers can cause invalid code or missed vectorization.
- Tail-call eligibility depends on divergence, preserved masks, stack argument area size, CSR matching, and SGPR/VGPR placement.
- Several comments identify known FIXME/TODO areas: inconsistent 16-bit ABI handling, flat/global addressing assumptions, vector legalization hacks, and incomplete strict bf16 handling.
- The visible chunk ends inside `lowerWaveReduce`, so the DPP reduction path is only partially visible.

**Study notes:**
- Start with `SITargetLowering::SITargetLowering`; it is the map of what SelectionDAG may emit directly versus what later hooks must lower.
- For ABI behavior, trace `LowerFormalArguments` alongside the allocation helpers; many implicit kernel/shader values are not ordinary IR arguments.
- For memory correctness, study `getTgtMemIntrinsic`, `isLegalAddressingMode`, and `allowsMisalignedMemoryAccessesImpl` together.
- For call behavior, `passSpecialInputs`, `isEligibleForTailCallOptimization`, and `LowerCall` explain how fixed ABI, chain calls, scratch resource passing, and convergence glue are represented.
- For machine pseudo expansion, the indirect-indexing helpers show how divergent VGPR indices force loop insertion and EXEC manipulation.

### Chunk 2: `chunk-ce77de29dd75-00002-of-00004`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

This chunk implements substantial AMDGPU SelectionDAG and MachineInstr custom lowering for Southern Islands/GCN targets. It translates AMDGPU pseudo instructions, LLVM IR intrinsics, vector operations, address-space casts, image/buffer memory operations, barriers, traps, and target-specific arithmetic into legal machine DAG nodes or machine instructions.

Important symbols and entry points include `SITargetLowering::EmitInstrWithCustomInserter`, `LowerOperation`, `ReplaceNodeResults`, `LowerINTRINSIC_WO_CHAIN`, `LowerINTRINSIC_W_CHAIN`, `LowerINTRINSIC_VOID`, `LowerGlobalAddress`, `lowerImage`, `lowerADDRSPACECAST`, vector lowering helpers, and buffer/image load-store helpers. `EmitInstrWithCustomInserter` handles many AMDGPU pseudos: wave reductions, scalar/vector 64-bit add/sub expansion, carry pseudos, indirect source/destination pseudos, traps, whole-wave returns, `SI_INIT_M0`, GWS handling, `S_SETREG_B32` optimization, and call/endpgm rewrites.

Configuration is heavily driven by `GCNSubtarget` feature predicates: wave32/wave64 behavior, GFX generation checks, D16 image support, G16/A16, NSA/partial NSA encodings, scalar subword loads, 64-bit literals, globally addressable scratch, trap handler ABI, clusters, architected SGPRs, LDS/VMEM-to-LDS capabilities, and GFX-specific bugs. Cache-policy validation uses `AMDGPU::CPol` masks that differ pre/post GFX12. Code object version 5 changes some implicit arguments from SGPR preload to kernarg loads.

Dependencies are LLVM CodeGen infrastructure (`SelectionDAG`, `SDValue`, `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineMemOperand`) and AMDGPU backend metadata/tables (`AMDGPUISD`, `AMDGPU::getMIMGOpcode`, `ImageDimIntrinsicInfo`, `MIMGBaseOpcodeInfo`, `MIMGDimInfo`, register classes, instruction opcodes, address-space constants). The lowering also depends on target ABI conventions such as HSA kernarg layout, queue pointer availability, return address live-ins, `M0`, `EXEC`, `VCC`, SGPR/VGPR classes, LDS static/dynamic sizing, and relocation/fixup policy.

The integration role is central: this file bridges generic LLVM operations and AMDGPU-specific instruction selection. It prevents generic legalizers from producing poor code for vectors, memory intrinsics, lane operations, and address-space casts, while also encoding target ABI rules before instruction selection and post-isel pseudo expansion. Memory lowering constructs precise `MachineMemOperand`s and intrinsic nodes so later passes such as instruction selection, memory legalization, shrink, CSE, and register allocation can choose correct encodings.

Notable lowering behavior:
- Wave reductions are expanded into DPP/swizzle/permute/readlane sequences, including special handling for 32-bit vs 64-bit values, wave32 vs wave64, and fsub/f64 negation.
- Vector ops are frequently split into halves or 2-element chunks to avoid full scalarization and stack-based legalization.
- `lowerLaneOp` rewrites lane intrinsics by widening sub-32-bit values, splitting large values, unrolling vectors, preserving convergence glue, and using DPALU-DPP constraints where available.
- `lowerImage` validates image intrinsic argument types, packs 16-bit gradients/coordinates, chooses NSA/default/partial NSA encodings, adjusts D16/TFE return types, and picks generation-specific MIMG opcodes.
- Buffer lowering handles raw/struct/tbuffer variants, byte/short widening or truncation, TFE returns, divergent scalar-buffer offsets via MUBUF, and GFX1250 offset safety checks.
- Address-space casts explicitly implement flat/local/private conversions, null preservation, aperture lookup, globally addressable scratch arithmetic, and constant-address 32-bit expansion/truncation.
- Trap/debugtrap lowering depends on HSA trap handler ABI and known hardware bugs.
- Global address lowering chooses LDS absolute handling, PAL/Mesa absolute moves, PC-relative fixups/relocs, or GOT loads.

Risks and sharp edges:
- Many paths silently return `Op`/`SDValue()` to defer or reject lowering; correctness depends on later legalizers/patterns handling those cases.
- Numerous operand indices are hard-coded for intrinsics; changes to intrinsic signatures can easily break lowering.
- Subtarget feature predicates are dense and generation-sensitive, especially for image encodings, D16 packing, GFX90A TFE restrictions, GFX1250 offset semantics, and trap behavior.
- Null handling in `lowerADDRSPACECAST` depends on `isKnownNonNull`, which is intentionally conservative and only recognizes a few node kinds.
- Memory operand sizing/alignment is adjusted manually in several places; incorrect widening can affect aliasing, cache policy, or legality.
- `copyToM0` and barrier lowering rely on glue and `M0` side effects, so scheduling/CSE assumptions are important.
- Several comments call out known workarounds, TODOs, or hardware bugs; these are likely regression-prone areas.

Study notes:
- Read this chunk as target-specific legalization policy rather than generic optimization code.
- Track each lowering by input layer: MachineInstr custom inserter, SelectionDAG operation lowering, result replacement, or intrinsic lowering.
- For image/buffer work, first identify intrinsic kind, data width, address width, cache policy, return shape, and generation encoding.
- For address-space casts, distinguish flat/local/private/global/constant32 paths and whether null must be preserved.
- For vector handling, note the backend preference for register-sized chunks and bitcast/pack strategies over stack legalization.
- For ABI-sensitive intrinsics, check OS, code object version, entry-function status, and availability of preloaded SGPRs before assuming a value source.

### Chunk 3: `chunk-ce77de29dd75-00003-of-00004`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

**Purpose:** This chunk implements AMDGPU SelectionDAG lowering, DAG combines, post-isel fixups, inline asm constraint handling, known-bits reasoning, loop alignment policy, divergence classification, and part of IR atomic expansion decisions for the SI/GCN backend.

**Important symbols and behavior:**
- Memory lowering:
  - `LowerSTORE` legalizes vector/i1 stores by address space, alignment, private element size, and flat/private scratch constraints.
  - Load/store vector handling splits, scalarizes, or widens unsupported vector sizes, especially v3/v4 and private/global/flat/local cases.
- FP lowering:
  - `LowerFDIV16/32/64`, `lowerFastUnsafeFDIV*`, `lowerFDIV_FAST` build AMDGPU reciprocal/div-scale/div-fmas/div-fixup sequences.
  - `lowerFSQRTF16/F32/F64` lowers sqrt using hardware sqrt/rsq plus correction steps depending on precision, denormals, and fast-math flags.
  - `LowerTrig` maps sin/cos to AMDGPU hardware trig nodes, with optional range reduction.
  - `LowerFFREXP` lowers frexp mantissa/exponent via AMDGPU intrinsics and handles a subtarget fract bug.
- DAG combines:
  - `PerformDAGCombine` dispatches target-specific combines for arithmetic, bitwise ops, selects, min/max, FP ops, vector element access, loads, and AMDGPUISD nodes.
  - Combines include `v_perm_b32` recognition, dot4 folding, med3/min3/max3 folding, 64-bit MAD formation, fdiv/sqrt rsq folding, f64 compare high-half reductions, carry-chain rewrites, and constant/FP canonicalization.
  - `calculateByteProvider`, `calculateSrcByte`, `matchPERM`, `resolveSources`, and related helpers analyze byte provenance through shifts, ors, truncs, extracts, loads, bswaps, and perms.
- Canonicalization:
  - `isCanonicalized` has both SelectionDAG and GlobalISel/MIR forms.
  - `getCanonicalConstantFP` folds NaNs and denormals according to function denormal mode.
  - `performFCanonicalizeCombine` handles constants, undef, and `v2f16 build_vector` cases.
- Post-selection:
  - `adjustWritemask` shrinks image instruction dmask/result type based on used extracted lanes.
  - `legalizeTargetIndependentNode` rewrites frame-index operands and physical i1 `CopyToReg` handling.
  - `PostISelFolding` applies image writemask folding and fixes `V_DIV_SCALE_*` undef operand register constraints.
  - `AddMemOpInit` inserts initialization/tied implicit operands for image/MUBUF instructions using TFE/LWE.
  - `AdjustInstrPostInstrSelection` legalizes VOP3 constant bus constraints and image operand alignment.
- Register/resource handling:
  - `wrapAddr64Rsrc`, `buildRSRC`, and `buildSMovImm32` construct resource descriptors via `REG_SEQUENCE`.
  - `finalizeLowering` reserves/replaces stack/scratch/frame registers, sets EXEC-copy SGPR, fixes implicit operands for wave32, limits occupancy, and adjusts aligned AGPR/VGPR classes.
- Inline asm:
  - `getRegForInlineAsmConstraint`, `getConstraintType`, `LowerAsmOperandForConstraint`, `getAsmOperandConstVal`, and `checkAsmConstraintVal*` define AMDGPU register/immediate constraints such as `s`, `v`, `a`, `VA`, `I/J/A/B/C`, `DA`, and `DB`.
- Analysis hooks:
  - `computeKnownBitsForTargetNode`, `computeKnownBitsForTargetInstr`, `computeKnownBitsForFrameIndex`, and `computeKnownAlignForTargetInstr` provide AMDGPU-specific value facts.
  - `isSDNodeSourceOfDivergence` marks private/flat loads, calls, divergent intrinsics, and atomics as divergence sources.
  - `denormalsEnabledForType` and `isKnownNeverNaNForTargetNode` feed FP legality/optimization decisions.
- Atomic IR expansion:
  - Visible helpers classify legal atomic RMW types and memory scopes.
  - `shouldExpandAtomicRMWInIR` begins deciding whether integer/FP atomics lower directly, expand to cmpxchg, custom expand, or are unsupported, depending on address space, type, metadata, subtarget features, denormal behavior, and system scope.

**Dependencies and configuration inputs:**
- Heavy dependencies on `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `SelectionDAG`, `MachineFunction`, `MachineRegisterInfo`, `KnownBits`, `KnownFPClass`, LLVM intrinsics, and AMDGPU address-space constants.
- Many decisions are gated by subtarget feature predicates such as `has16BitInsts`, `hasMad64_32`, `hasDot*Insts`, `hasDwordx3LoadStores`, `hasScalarSubwordLoads`, `hasDenormModeInst`, `hasLoopHeadInstSplitSensitivity`, `hasInstPrefetch`, atomic feature flags, and denormal/FP mode settings.
- Metadata and function attributes influence atomic legality, notably `amdgpu.no.remote.memory`, `amdgpu.no.fine.grained.memory`, `amdgpu.ignore.denormal.mode`, `noalias.addrspace`, and `amdgpu-unsafe-fp-atomics`.

**Integration role:** This code is central glue between LLVM generic DAG/IR semantics and AMDGPU machine instructions. It preserves target legality, exploits AMDGPU-specific instructions, handles hardware errata and mode-register constraints, and feeds later instruction selection, register allocation, and machine scheduling with better-shaped DAG/MIR.

**Risks and sharp edges:**
- FP correctness is sensitive to fast-math flags, denormal modes, NaN/sNaN behavior, DX10 clamp mode, and strict exception assumptions.
- Byte-provider and `v_perm` combines are complex recursive pattern matchers with depth limits; small semantic mistakes can silently miscompile packed/sub-dword code.
- Atomic legality depends on hardware generation, memory location metadata, scope, remote/fine-grained memory behavior, and denormal support; conservative or unsafe choices affect correctness.
- Post-isel rewrites mutate users, chains, dmask/result types, and tied operands, so stale assumptions can break machine verifier constraints.
- The chunk ends mid-function inside `shouldExpandAtomicRMWInIR`, so the full atomic decision table is not visible here.

**Study notes:**
- Read this as several subsystems in one file: custom lowering, DAG combines, post-isel repair, asm constraints, value tracking, and atomic policy.
- For backend changes, identify the exact stage first: SelectionDAG lowering vs DAG combine vs post-isel vs MIR/finalize behavior.
- Most transformations require checking subtarget predicates, divergence/uniformity, legality, one-use constraints, and fast-math/denormal semantics together.

### Chunk 4: `chunk-ce77de29dd75-00004-of-00004`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.cpp`

This chunk covers AMDGPU SelectionDAG/IR lowering decisions around atomics, register class selection, uniformity handling, memory metadata propagation, and custom IR expansion for flat/private/shared/global atomic operations.

Important symbols and behavior:

- `SITargetLowering::shouldExpandAtomicLoadInIR` / `shouldExpandAtomicStoreInIR`
  - Expand atomic loads/stores only for `AMDGPUAS::PRIVATE_ADDRESS`.
  - Uses `getPrivateAtomicExpansionKind(*getSubtarget())`; otherwise leaves atomics legal.

- `SITargetLowering::shouldExpandAtomicCmpXchgInIR`
  - Private address-space cmpxchg uses private atomic expansion.
  - Flat cmpxchg normally remains hardware-lowered unless `flatInstrMayAccessPrivate(CmpX)` and the value type is 64-bit.
  - 64-bit flat atomics that may alias private memory get `AtomicExpansionKind::CustomExpand`.

- Atomic RMW handling visible at the start of the chunk
  - Floating-point `FAdd`, `FMin`, and `FMax` legality depends heavily on address space, type, use of return value, and subtarget feature predicates.
  - Uses `AtomicExpansionKind::None`, `CmpXChg`, or `CustomExpand`.
  - `ReportUnsafeHWInst(...)` gates direct hardware instruction use, apparently tracking unsafe hardware atomic cases.
  - LDS/local float and double `fmin/fmax` are treated as directly supported; unsupported cases fall back to cmpxchg expansion.

- `SITargetLowering::getRegClassFor`
  - Chooses SGPR/VGPR/AGPR-compatible register classes based on divergence.
  - Uniform `VReg_1` maps to scalar registers, with wave32/wave64 affecting SGPR width.
  - Divergent values in SGPR classes move to AV classes on GFX90A, otherwise VGPR equivalents.

- `hasCFUser` and `requiresUniformRegister`
  - Detects uses of control-flow mask values by AMDGPU control-flow intrinsics such as `amdgcn_if`, `amdgcn_else`, `amdgcn_loop`, and `amdgcn_end_cf`.
  - Also treats inline asm outputs constrained to SGPR classes as requiring uniform registers.
  - The comments flag this as a workaround around uniformity/divergence analysis limitations.

- `isReassocProfitable`
  - DAG version favors reassociation when it preserves uniformity or helps form base-plus-offset memory access patterns.
  - MachineRegisterInfo version currently only checks `MRI.hasOneNonDBGUse(N0)` and has a FIXME for regbank handling.

- `getTargetMMOFlags`
  - Converts LLVM IR metadata into `MachineMemOperand` flags:
    - `"amdgpu.noclobber"` -> `MONoClobber`
    - `"amdgpu.last.use"` -> `MOLastUse`

- `emitExpandAtomicAddrSpacePredicate`
  - Core custom IR expansion for atomics whose flat pointer may refer to private memory, and for full flat emulation of some floating atomic RMWs.
  - Splits the original block and creates:
    - `atomicrmw.shared`
    - `atomicrmw.check.private`
    - `atomicrmw.private`
    - `atomicrmw.global`
    - `atomicrmw.phi`
    - `atomicrmw.end`
  - Emits runtime checks using:
    - `llvm.amdgcn.is.shared`
    - `llvm.amdgcn.is.private`
  - Private path lowers atomic RMW into ordinary aligned load/compute/store, or cmpxchg into load/compare/store-like value construction via `buildCmpXchgValue`.
  - Shared/global paths clone or move the original atomic, with address-space casts to LDS/global as needed.
  - For partial expansion, it attaches `MD_noalias_addrspace` metadata excluding private address space to avoid re-expansion.

- `convertScratchAtomicToFlatAtomic`
  - Converts private-address-space atomic pointer operands to flat pointers with a pointer cast named `"scratch.ascast"`.
  - Used by atomic RMW, cmpxchg, load, and store expansion paths.

- `emitExpandAtomicRMW`
  - Private atomics are converted to flat atomics.
  - Canonicalizes idempotent zero-valued `Sub`, `Or`, and `Xor` atomics into `Add 0`.
  - Only flat-address-space RMWs proceed to address-space predicate expansion.

- `emitExpandAtomicCmpXchg`
  - Private cmpxchg converts to flat.
  - Other cases use `emitExpandAtomicAddrSpacePredicate`.

- `emitExpandAtomicLoad` / `emitExpandAtomicStore`
  - Only support private-to-flat conversion.
  - Non-private expansion reaches `llvm_unreachable`.

- `lowerIdempotentRMWIntoFencedLoad`
  - Replaces an idempotent atomic RMW with an atomic load when ordering is not release-or-stronger.
  - Preserves ordering, sync scope, metadata, and name.
  - Avoids release semantics because removing the store side could skip required cache flushing.

Key dependencies visible in this chunk:

- LLVM IR classes: `AtomicRMWInst`, `AtomicCmpXchgInst`, `LoadInst`, `StoreInst`, `IRBuilder`, `BasicBlock`, `PHINode`, `Instruction`, `CallInst`, `InlineAsm`.
- AMDGPU address-space constants: `AMDGPUAS::PRIVATE_ADDRESS`, `FLAT_ADDRESS`, `LOCAL_ADDRESS`, `GLOBAL_ADDRESS`, `BUFFER_FAT_POINTER`.
- AMDGPU subtarget feature predicates such as `hasAtomicFaddRtnInsts`, `hasFlatAtomicFaddF32Inst`, `hasLDSFPAtomicAddF32`, `hasAtomicFMinFMaxF32FlatInsts`, and related global/flat f64/f32 feature checks.
- AMDGPU register classes and register utilities: `AMDGPU::VReg_1RegClass`, `SReg_32RegClass`, `SReg_64RegClass`, `SIRegisterInfo`.
- LLVM intrinsics: `amdgcn_is_shared`, `amdgcn_is_private`, and AMDGPU control-flow intrinsics.

Integration role:

This code sits at the boundary between LLVM IR atomic semantics and AMDGPU hardware/legalization constraints. It decides whether atomics can become native target instructions, need cmpxchg expansion, need private-memory conversion, or require custom runtime address-space dispatch. It also feeds later machine lowering by selecting scalar/vector register classes, preserving memory operand metadata, and tagging rewritten flat atomics to prevent repeated expansion.

Risks and sharp edges:

- Atomic legality is highly subtarget-specific; incorrect feature predicates could silently select unsupported or unsafe hardware atomics.
- `emitExpandAtomicAddrSpacePredicate` mutates CFG and moves/clones the original atomic instruction, so PHI construction, use replacement, and metadata handling are correctness-sensitive.
- The private path implements atomics as non-atomic load/compute/store because private memory is per-work-item; this relies on the address-space classification being correct.
- The TODO notes that metadata unioning is incomplete when setting `MD_noalias_addrspace`.
- Inline asm uniform-register detection is explicitly approximate and may over-classify mixed SGPR/VGPR outputs.
- `hasCFUser` assumes mask values are not cast and filters by integer bit width equal to wave size, which may miss transformed values.
- The machine-level reassociation profitability function is intentionally incomplete for register banks.

Study notes:

- Read this chunk alongside AMDGPU address-space rules: private, local/LDS, global, flat, and buffer-fat-pointer behavior drive most decisions.
- Track atomic lowering by asking three questions: address space, operation/type, and whether the return value is used.
- `CustomExpand` here means LLVM IR is rewritten before normal target lowering, not merely that a later machine pseudo is selected.
- The flat atomic expansion is mainly a runtime dispatch problem: detect shared/private/global, then emit the address-space-specific operation that is legal for the target.
