# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrepareAGPRAlloc.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrepareAGPRAlloc.cpp`
Purpose: machine pass that relaxes immediate-move register constraints so later allocation can choose AGPR or VGPR when legal.

Important symbols/configuration:
- `AMDGPUPrepareAGPRAllocImpl::run` rewrites:
  - `V_MOV_B32_e32` with inline constant
  - `V_ACCVGPR_WRITE_B32_e64` with immediate
  - `V_MOV_B64_e64` / `V_MOV_B64_PSEUDO` with legal AV64 pseudo immediates
  into `AV_MOV_B32_IMM_PSEUDO` / `AV_MOV_B64_IMM_PSEUDO`.
- `isAV64Imm` delegates legality to `SIInstrInfo::isLegalAV64PseudoImm`.
- Pass bails out if `AGPR0` is reserved.

Dependencies/integration:
- Uses AMDGPU subtarget/instr info and machine register info.
- Legacy and new PM wrappers both preserve all analyses.

Risks:
- This is intentionally narrow: only simple immediate materializations are rewritten.
- The reserved-AGPR early exit means behavior differs significantly across subtargets/configurations.
- It mutates opcodes in place without additional legality checks beyond immediate suitability.

Study notes:
- The file’s goal is not allocation itself; it prepares MIR so later passes/RA can widen constraints when needed.
