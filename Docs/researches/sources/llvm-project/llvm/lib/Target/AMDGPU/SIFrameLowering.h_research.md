# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.h

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.h`
Purpose: declaration of the AMDGPU-specific frame-lowering implementation class.

Important symbols/configuration:
- `class SIFrameLowering final : public AMDGPUFrameLowering`.
- Declares entry prologue helpers, standard `emitPrologue`/`emitEpilogue`, callee-save determination and slot assignment, CSR spill/restore hooks, frame-finalization hooks, call-frame pseudo elimination, stack-ID support, and SP/FP policy helpers.
- `hasFPImpl` is overridden in `protected`; scratch-init and scratch-resource helpers are private.

Dependencies:
- Inherits from `AMDGPUFrameLowering`; includes `SIRegisterInfo.h` because many APIs traffic in AMDGPU register classes and policies.

Integration role:
- Defines the public contract used by generic LLVM frame-lowering infrastructure and AMDGPU backend passes to ask for stack-pointer, callee-save, and prologue/epilogue behavior.

Risks:
- Header exposes a large surface area, indicating this class coordinates many backend phases; changes here have broad knock-on effects across PEI, scavenging, and target-specific lowering.

Study notes:
- The header is a roadmap: group methods into entry scratch setup, CSR handling, slot assignment/spilling, frame-finalization hooks, and SP/FP policy. The detailed behavior is all in the `.cpp`.
