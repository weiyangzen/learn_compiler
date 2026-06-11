# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp/chunk-ba61e1bff8fa-00001-of-00002_research.md` |
| 2 | 262144-419189 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp/chunk-ba61e1bff8fa-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ba61e1bff8fa-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp`

This chunk implements much of LLVM AMDGPU `SIInstrInfo`, the target instruction-info layer for Southern Islands/GCN-style AMDGPU codegen. It supplies target hooks for register copies, rematerialization, memory clustering, stack spills/restores, pseudo expansion, branch analysis/insertion, operand legality, instruction verification, and SALU-to-VALU lowering.

Important symbols and configuration:
- `SIInstrInfo::SIInstrInfo(const GCNSubtarget &ST)` wires generated AMDGPU instruction descriptors to `SIRegisterInfo RI`, the subtarget, and scheduler model.
- Hidden options:
  - `amdgpu-s-branch-bits`: debug limit for branch offset range.
  - `amdgpu-fix-16-bit-physreg-copies`: enables special 16/32-bit physical copy repair.
- Register/copy machinery:
  - `copyPhysReg`, `expandSGPRCopy`, `indirectCopyToAGPR`, `reportIllegalCopy`.
  - Handles SGPR/VGPR/AGPR copies, true16 copies, SCC/VCC special cases, GFX908 AGPR indirect copies through temporary VGPRs, and GFX90A direct AGPR moves.
- Memory analysis:
  - `areLoadsFromSameBasePtr`, `getMemOperandsWithOffsetWidth`, `shouldClusterMemOps`, `shouldScheduleLoadsNear`, `areMemAccessesTriviallyDisjoint`.
  - Handles DS, SMRD, MUBUF/MTBUF, image, FLAT memory families and computes base operands, offsets, and widths.
- Spill/restore:
  - `getSGPRSpillSaveOpcode`, `getVGPRSpillSaveOpcode`, `getAVSpillSaveOpcode`, corresponding restore helpers, `storeRegToStackSlot`, `loadRegFromStackSlot`.
  - Selects spill pseudos by register class, size, WWM flag, and MAI/AGPR availability.
- Pseudo expansion:
  - `expandPostRAPseudo` lowers many AMDGPU pseudos and terminator-form pseudos into real instructions or bundles.
  - Covers `S_MOV_*_term`, spill-to-VGPR pseudos, AV/V_MOV 64-bit pseudos, indirect register indexing, PC-relative address pseudos, strict WWM/WQM, `SI_RETURN`, stack-base setup, BF16 packed max pseudo, and others.
- Branch support:
  - `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `insertIndirectBranch`, `isBranchOffsetInRange`.
  - Maps `BranchPredicate` values to SOPP/SOPK branch opcodes and supports long branch expansion via `s_add_pc_i64` or `s_getpc_b64` plus arithmetic.
- Select support:
  - `insertVectorSelect`, `canInsertSelect`, `insertSelect`, `insertEQ`, `insertNE`.
  - Uses `V_CNDMASK_B32`, `S_CSELECT_B32/B64`, and lane-mask constants for EXEC/VCC/SCC predicates.
- Operand folding/legalization:
  - `foldImmediate`, `getConstValDefinedInReg`, `getImmOrMaterializedImm`, `isInlineConstant`, `isImmOperandLegal`, `isOperandLegal`.
  - Includes FMA immediate folding into `V_FMAAK/V_FMAMK/V_MADAK/V_MADMK`, literal/constant-bus checks, subregister immediate extraction, and copy folding.
- Instruction transformation:
  - `convertToThreeAddress` and `convertToThreeAddressImpl` convert two-address MAC/FMAC/MFMA/WMMA forms to three-address forms, updating live variables/intervals.
  - `canShrink`, `buildShrunkInst`, `commuteInstructionImpl`, `findCommutedOpIndices` manage VOP3/VOP2 shrinking and commuting.
- Verification:
  - `verifyInstruction` is a large target-specific verifier for operand count, register classes, SDWA/DPP/image/VOP constant-bus restrictions, SOPK immediates, movrel implicit operands, EXEC implicit reads, SMRD/FLAT/DS restrictions, AGPR load/store constraints, packed FP32 GFX12 rules, and hardware hazards.
- SALU-to-VALU:
  - `getVALUOp` maps many scalar opcodes to vector equivalents, with subtarget-dependent choices for carry behavior and true16/fake16 instruction forms.

Dependencies visible in this chunk are almost entirely LLVM CodeGen and AMDGPU target internals: `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `LiveVariables`, `LiveIntervals`, `RegScavenger`, `GCNSubtarget`, `SIMachineFunctionInfo`, generated `AMDGPUGenInstrInfo.inc`, and searchable AMDGPU tables.

Integration role: this file is a central backend policy layer. Selection, register allocation, post-RA expansion, branch relaxation, scheduling, verification, and hazard-sensitive lowering all call into this implementation to understand what AMDGPU instructions mean and how illegal or pseudo forms become legal machine code.

Risks and study notes:
- Many paths are subtarget-sensitive; GFX908, GFX90A, GFX10+, GFX11+, GFX12+, true16, MAI, SDWA, DPP, flat scratch, and branch-offset quirks all affect legality.
- Copying between SGPR/VGPR/AGPR is high risk because illegal vector-to-scalar copies are diagnosed or rewritten, and AGPR paths may require scavenged temporaries.
- Memory alias/disjoint logic is conservative and relies on named operands plus memoperands; missing or unusual memoperands often force `false`.
- `expandPostRAPseudo` mutates or erases instructions in place; operand order and implicit operands are critical.
- Constant bus and literal legality are recurring constraints. Folding or commuting operands can silently make an instruction illegal if SGPR/literal counts are not rechecked.
- The verifier is the best map of backend invariants: when studying AMDGPU instruction forms, read `verifyInstruction` alongside TableGen operand definitions.

### Chunk 2: `chunk-ba61e1bff8fa-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.cpp`

Partial chunk covers AMDGPU `SIInstrInfo` backend logic for operand legalization, SALU-to-VALU lowering, waterfall loop construction, instruction sizing/encoding, memory-offset legality, uniformity analysis, and scheduling/prologue helpers.

**Purpose:**  
This section implements core AMDGPU machine-instruction rewriting after instruction selection. It legalizes operands that must be SGPRs, creates waterfall loops when per-lane VGPR values must feed scalar operands, lowers scalar instructions to vector equivalents, splits unsupported scalar 64-bit operations, and provides target hooks used by scheduling, register allocation, MIR serialization, instruction encoding, and compare optimization.

**Important symbols and behavior:**

- `generateWaterFallLoop(...)` splits a machine basic block into loop/body/remainder blocks, saves/restores `EXEC`, optionally saves/restores `SCC`, updates dominators, and calls `emitLoadScalarOpsFromVGPRLoop` so VGPR scalar operands are iterated lane-value by lane-value as SGPRs.
- `extractRsrcPtr(...)` extracts a pointer from a VGPR resource descriptor and builds a zero/default SGPR resource descriptor using `getDefaultRsrcDataFormat()`.
- `SIInstrInfo::legalizeOperands(...)` is a central dispatcher for operand legality:
  - handles VOP2/VOP3/SMRD/FLAT legalization;
  - normalizes `PHI`, `REG_SEQUENCE`, `INSERT_SUBREG`;
  - converts VGPR scalar operands with `V_READFIRSTLANE_B32`;
  - waterfalls image, MUBUF/MTBUF, shader resource, sampler, call, and `soffset` operands when scalar form is required.
- `SIInstrInfo::moveToVALU(...)` and `moveToVALUImpl(...)` drive conversion of scalar instructions or SGPR-producing copies into VALU-compatible forms.
- `legalizeOperandsVALUt16(...)` handles real true-16 register-size mismatches by adding `lo16` subregs or creating `REG_SEQUENCE` values.
- Scalar lowering helpers include:
  - `lowerSelect`
  - `lowerScalarAbs`
  - `lowerScalarAbsDiff`
  - `lowerScalarXnor`
  - `splitScalarNotBinop`
  - `splitScalarBinOpN2`
  - `splitScalar64BitUnaryOp`
  - `splitScalar64BitBinaryOp`
  - `splitScalarSMulU64`
  - `splitScalarSMulPseudo`
  - `splitScalar64BitBCNT`
  - `splitScalar64BitBFE`
  - `splitScalar64BitCountOp`
- `addUsersToMoveToVALUWorklist(...)`, `addSCCDefUsersToVALUWorklist(...)`, and `addSCCDefsToVALUWorklist(...)` propagate lowering through dependent users, especially when `SCC` uses become vector condition-mask uses.
- `getDestEquivalentVGPRClass(...)` maps SGPR-like destination classes to VGPR/AGPR equivalents for moved instructions.
- `getDefaultRsrcDataFormat()` and `getScratchRsrcWords23()` encode generation- and OS-specific resource descriptor defaults.
- `getInstSizeInBytes(...)` estimates emitted instruction size, including literals, MIMG NSA words, bundles, inline asm, D16 pseudos, FMA-mix pseudos, and branch offset bug padding.
- `pseudoToMCOpcode(...)` maps target pseudos to MC opcodes by subtarget encoding family, with special handling for GFX9 renames, SDWA encodings, MFMA early-clobber variants, GFX90A/GFX940 fallback, GFX11.7/GFX12.5 fallback, and asm-only opcodes.
- `isLegalMUBUFImmOffset`, `splitMUBUFOffset`, `isLegalFLATOffset`, `splitFlatOffset`, and `allowNegativeFlatOffset` encode subtarget-specific offset legality and hardware bug workarounds.
- `getValueUniformity(...)` and `getGenericValueUniformity(...)` classify machine defs as default, always uniform, or never uniform based on opcode, memory address space, atomics, copies, register banks, intrinsics, and globally addressable scratch behavior.
- `optimizeCompareInstr(...)` folds redundant scalar compares when prior SCC-producing ops already establish the needed condition, and can replace unused `s_and` plus compare with `s_bitcmp`.
- Target hooks here include hazard recognizer creation, MIR target flag serialization, live-range split opcode choice, PHI copy placement, prologue classification, latency computation, stack-slot recognition, and DS shader type encoding.

**Dependencies visible in the chunk:**

- LLVM codegen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineOperand`, `MachineDominatorTree`, `MachineMemOperand`, `RegScavenger`, `LiveIntervals`, `VirtRegMap`, `ScheduleDAG`, `ScheduleDAGMI`.
- AMDGPU target tables and helpers: `AMDGPU::*` opcodes/registers/subregs, `SIInstrFlags`, `SIEncodingFamily`, `AMDGPU::OpName`, `LaneMaskConstants`, `SIMachineFunctionInfo`, `GCNSubtarget`, `SIRegisterInfo`, `GCNHazardRecognizer`.
- Subtarget feature checks are pervasive: wave32/wave64, GFX generation, GFX90A/GFX940/GFX11.7/GFX12.5/GFX13, real true16, addr64, add-no-carry, flat-offset support, scratch-offset bugs, restricted `soffset`, unpacked D16 VMEM, globally addressable scratch.

**Integration role:**

This code is a backend legalization and target-policy hub. It bridges selected AMDGPU machine instructions to forms acceptable by hardware encoding, register allocation, scheduling, and later MC emission. Waterfall-loop generation changes CFG shape and dominator information; SALU-to-VALU lowering changes register classes and propagates through users; encoding and size hooks inform branch relaxation, assembly emission, scheduling, and MIR stability.

**Risks and sharp edges:**

- Waterfall loops mutate CFG, `EXEC`, `SCC`, kill flags, PHIs, and dominators; mistakes can cause miscompiles across divergent control flow.
- Several scans are intentionally bounded or local to one block, such as SCC inversion and EXEC modification checks; missed inter-block behavior is conservatively treated as unsafe in some places but not all transformations are global.
- Physical SGPR copy handling for `SI_CALL_ISEL` relies on local scanning until redefinition and later waterfall creation.
- Offset legality encodes many architecture-specific bugs; changing conditions without hardware knowledge risks invalid memory instructions.
- `getInstSizeInBytes` must match MC encoding behavior, especially literals, D16 pseudos, branch errata, and NSA operands.
- True16 handling is transitional and comments note it can be removed after SGPR16 support; this area is likely sensitive to register-class mismatches.
- `optimizeCompareInstr` deletes or rewrites SCC-producing instructions only after proving SCC availability and invertibility; live/dead flag maintenance is critical.

**Study notes:**

Start with `legalizeOperands`, `moveToVALUImpl`, and `generateWaterFallLoop`; they explain most transformations in this chunk. Track three recurring invariants: whether an operand must be SGPR or can be VGPR, whether `SCC`/`EXEC` semantics are preserved, and whether the selected opcode is encodable for the active subtarget. For memory instructions, study resource descriptor rewriting and offset splitting together, since both are hardware-contract code rather than general optimization.
