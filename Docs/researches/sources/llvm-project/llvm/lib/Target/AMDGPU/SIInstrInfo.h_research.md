# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.h

Source group: `group-006457-f95bcf02894d`
Grouped report: `Docs/researches/groups/group-006457-f95bcf02894d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrInfo.h`

`SIInstrInfo` is the central AMDGPU backend instruction-info interface for the SI/GCN family. It extends generated instruction metadata (`AMDGPUGenInstrInfo`) with target-specific legality checks, opcode/property classification, branch analysis and insertion, spill/load/store helpers, pseudo expansion, post-RA hazard handling, waitcnt handling, operand legalization, scalar-to-vector lowering, constant-bus/immediate encoding checks, and MIR serialization hooks. The header also exposes small utility types used by legalization passes, notably `SIInstrWorklist` and `V2PhysSCopyInfo`.

Important symbols and configuration:
- `DefaultMemoryClusterDWordsLimit` and MMO target flags `MONoClobber`, `MOLastUse`, `MOCooperative`, `MOThreadPrivate` annotate AMDGPU-specific memory semantics.
- `SIInstrWorklist` manages rewrite queues plus a deferred set, implying multi-phase instruction mutation.
- `TargetOperandFlags` defines ELF/relocation-flavored operand encodings such as `MO_GOTPCREL32_HI`, `MO_REL64`, `MO_FAR_BRANCH_OFFSET`, `MO_ABS64`.
- `BranchPredicate` plus `getBranchOpcode`/`getBranchPredicate` encode SCC/VCC/EXEC-based branch semantics.
- The class stores `SIRegisterInfo`, `GCNSubtarget`, `TargetSchedModel`, and lazily built `AMDGPUMIRFormatter`, showing tight coupling to register banking, subtarget generation, scheduling, and MIR text I/O.

Dependencies visible here are LLVM CodeGen core types (`MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `LiveIntervals`, `ScheduleHazardRecognizer`, `MachineMemOperand`, etc.) and AMDGPU-specific headers (`AMDGPUMIRFormatter.h`, `AMDGPUMCTargetDesc.h`, `SIRegisterInfo.h`, `AMDGPUBaseInfo.h`). Generated opcode/descriptor content comes from `AMDGPUGenInstrInfo.inc`, so many helpers rely on `TSFlags` bits such as `SIInstrFlags::SALU`, `VALU`, `MUBUF`, `FLAT`, `IsAtomicRet`, `WQM`, `Spill`, `DPP`, `IsMAI`, `FPClamp`, and many others.

Integration role:
- This is the main semantic layer consumed by instruction selection aftermath, peepholes, scheduling, RA, spill code, pseudo lowering, control-flow lowering, and MIR parsing/printing.
- The huge family of `is*` predicates is effectively the ABI between TableGen-emitted opcode descriptors and later backend passes.
- Public helpers like `legalizeOperands`, `moveToVALU`, `expandPostRAPseudo`, `insertBranch`, `analyzeCompare`, `foldMemoryOperandImpl`, and hazard recognizer constructors indicate this class is active across most late backend phases.

Risks and maintenance hotspots:
- The class is very broad; correctness depends on consistency between hardcoded switch-based opcode logic and `TSFlags`/TableGen metadata.
- Comments explicitly call out sync requirements with generated mappings and hardware behavior, e.g. barrier behavior, soft waitcnt opcodes, true16/fake16 operand rules, scratch/flat ambiguity.
- Many helpers encode architecture-generation subtleties (`gfx11`, `gfx12+`, packed math, MFMA/WMMA/SWMMAC, barrier split instructions). Subtarget drift can easily break legality or scheduling.
- Several methods mutate CFG or insert waterfall/readlane copies, so pass ordering and SSA assumptions matter; comments note SSA-only assumptions for some EXEC-tracking helpers.
- Some APIs are conservatively named and intentionally over-approximate (`mayAccessScratch`, `hasUnwantedEffectsWhenEXECEmpty`), which is safe but can inhibit optimization.

Study notes:
- Read this file as an index of backend responsibilities rather than implementation detail; clusters of methods reveal optimization domains: branch/control flow, memory/spills, scalar/vector legalization, encoding legality, scheduling/hazards, EXEC uniformity.
- The opcode-classification helpers are especially important because later passes likely depend on them instead of re-inspecting descriptors directly.
- The free functions at the end (`getVRegSubRegDef`, `execMayBeModifiedBeforeUse`, namespace `AMDGPU` opcode-mapping helpers) are part of the same semantic surface and bridge between machine SSA reasoning and generated mapping tables.
- `SI::KernelInputOffsets` exposes fixed ABI offsets for kernel input buffer fields, which is small but directly ABI-relevant.
