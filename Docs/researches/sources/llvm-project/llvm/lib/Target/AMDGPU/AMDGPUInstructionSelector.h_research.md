# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.h

Source group: `group-006436-f0b8475d3eb5`
Grouped report: `Docs/researches/groups/group-006436-f0b8475d3eb5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.h`
- Purpose: declares the GlobalISel instruction selector for AMDGPU, i.e. the target-specific layer that turns generic `MachineInstr` operations into AMDGPU machine opcodes and operand forms.
- Important symbols: `AMDGPUInstructionSelector` derives from `InstructionSelector`; public entry points are `select`, `setupMF`, `getName`, and the constructor taking `GCNSubtarget`, register-bank info, and target machine. `GEPInfo` summarizes address decomposition into SGPR/VGPR pieces plus immediate offset.
- Generated/config integration: the anonymous-namespace and class-scope `#include "AMDGPUGenGlobalISel.inc"` blocks inject predicate bitsets, predicate declarations, temporaries, and the tablegen-generated `selectImpl`. This header is tightly coupled to TableGen output.
- Selection surface: the class exposes a very large set of specialized selectors such as `selectCOPY`, `selectG_INTRINSIC`, `selectG_LOAD_STORE_ATOMICRMW`, `selectTensorLoadStore`, `selectWaveShuffleIntrin`, plus many address/operand render helpers like `selectSmrdImm`, `selectMUBUFAddr64`, `selectFlatOffset`, and VOP3/VINTERP modifier selectors.
- Dependencies: directly depends on `SIDefines.h`, GlobalISel base classes, LLVM IR compare predicates, and AMDGPU target classes (`GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `AMDGPURegisterBankInfo`, `AMDGPUTargetMachine`). Many methods also assume `MachineRegisterInfo`, `MachineIRBuilder`, `TargetRegisterClass`, and value tracking are available at selection time.
- Integration role: this is the central ABI/codegen boundary for AMDGPU GlobalISel; it mediates register bank constraints, wave-sensitive lane mask handling, addrmode matching, inline immediates, compare opcode selection, and intrinsic lowering before final machine encoding.
- Risks: declaration density is high, so behavior is distributed across many specialized helpers and generated matchers; address selection helpers encode many legality constraints (`DS`, `MUBUF`, flat scratch, SMRD), making regressions likely when subtarget rules change. The `MachineRegisterInfo *MRI` and `const GCNSubtarget *Subtarget` cached members also imply strong pass setup ordering requirements.
- Study notes: read this together with the `.cpp` implementation and `AMDGPUGenGlobalISel.inc`; trace from `select` into `selectImpl`, then study families of helpers by concern: generic op lowering, intrinsic lowering, address selection, and operand renderer functions.
