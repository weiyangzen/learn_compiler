# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.cpp

Source group: `group-006462-732e48893ad3`
Grouped report: `Docs/researches/groups/group-006462-732e48893ad3_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.cpp`

Implements AMDGPU’s concrete `TargetRegisterInfo` for SI/GCN backends. This is the backend’s register-policy core: it decides which physical registers are reserved or callee-saved, how frame indices become real addressing modes, how SGPR/VGPR/AGPR classes are related, and how spills/restores are emitted for scalar, vector, and accumulator registers.

Important symbols and behavior:
- `EnableSpillSGPRToVGPR`: hidden flag enabling SGPR-to-VGPR spilling.
- `SIRegisterInfo::RegSplitParts` and `SubRegFromChannelTable`: lazily initialized lookup tables that map register widths/subregister layouts to subreg indices. They underpin tuple splitting, spill decomposition, and `getSubRegFromChannel`.
- `SGPRSpillBuilder`: central helper for SGPR spill/restore lowering. It scavenges temporary VGPR/SGPRs, saves/restores `EXEC`, handles wave32 vs wave64, and supports two fallback paths:
  - spill SGPRs into VGPR lanes (`SI_SPILL_S32_TO_VGPR` / `SI_RESTORE_S32_FROM_VGPR`)
  - spill through scratch memory using a temporary VGPR plus scratch load/store ops
- `getReservedRegs`: extensive reservation policy for special registers (`EXEC`, `FLAT_SCR`, `M0`, `SCC`-like pseudos, apertures, trap regs, `XNACK_MASK`, `LDS_DIRECT`, scratch RSRC, frame/base/SP regs, WWM helpers, AGPR/VGPR copy scratch regs, spill helper regs).
- `buildSpillLoadStore`: the most complex lowering routine. It emits actual scratch/MUBUF/flat-scratch spills, handles AGPR<->VGPR conversion, alignment-sensitive tuple splitting, large offsets via scavenged SGPR/VGPR temporaries, wave-size swizzling, WWM restore hazards, partial 16-bit restores, and block CSR load liveness fixes.
- `eliminateFrameIndex`: large switch that lowers frame-index-bearing pseudos and arithmetic. It special-cases SGPR spill pseudos, VGPR/AGPR/AV spills, WWM scratch flows, `V_ADD_*` / `S_ADD_*` folding, flat scratch vs MUBUF addressing, and emergency scavenging paths.
- Register-class selection helpers: `getVGPRClassForBitWidth`, `getAGPRClassForBitWidth`, `getVectorSuperClassForBitWidth`, `getEquivalent*Class`, `isProperlyAlignedRC`, `getVGPR64Class`.
- Allocation/analysis helpers: `getRegPressureLimit`, `getRegAllocationHints` for true16 pairing, `findReachingDef`, `findUnusedRegister`, `isUniformReg`, `getNumUsedPhysRegs`.

Dependencies and integration:
- Depends heavily on `GCNSubtarget` for wave mode, flat scratch availability, aligned VGPR requirements, GFX90A/MAI capabilities, occupancy/register count limits, and opcode legality.
- Coupled with `SIMachineFunctionInfo` for reserved helper regs, spill-lane mappings, WWM metadata, scratch descriptors, and CSR block masks.
- Uses `SIInstrInfo`/`AMDGPU` opcode metadata for named operands, legal offsets, scratch opcode families, and copy/add builders.
- Interacts with PEI/regalloc infrastructure via `RegScavenger`, `LiveIntervals`, `LiveRegUnits`, `SlotIndexes`, `MachineFrameInfo`, and `MachineDominators`.

Risks and sharp edges:
- Many fallback paths depend on scarce scavenged regs; some unsupported cases diagnose or `report_fatal_error`, especially around SCC liveness and no-register-left situations.
- `EXEC` save/restore manipulation is delicate; incorrect lane-mask handling would corrupt inactive lanes or WWM semantics.
- Alignment-sensitive tuple spilling and AGPR/VGPR crossover paths are brittle, especially on gfx90a+/aligned-VGPR targets.
- Several comments mark incomplete handling (`FIXME`) for SCC preservation, verifier issues around AV classes, frame-base materialization, and ABI/runtime-computed block masks.

Study notes:
- Read in layers: reservation policy, frame-index elimination, then spill machinery.
- Trace `spillSGPR`/`restoreSGPR` together with `buildVGPRSpillLoadStore` and `buildSpillLoadStore`; that is the core scalar spill story.
- Wave32/wave64 and flat-scratch/MUBUF branching explain much of the code structure.
- The helper methods near the end are the bridge from TableGen register classes to runtime backend policy.
