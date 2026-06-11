# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.h

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.h`
Purpose: public declaration of the new-pass-manager wrapper for the AMDGPU SI operand-folding pass.

Important symbols/configuration:
- `llvm::SIFoldOperandsPass : OptionalPassInfoMixin<SIFoldOperandsPass>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getRequiredProperties()` requires `MachineFunctionProperties().setIsSSA()`.

Dependencies:
- Only includes `llvm/CodeGen/MachinePassManager.h`; implementation details live in the `.cpp`.

Integration role:
- Exposes the pass to LLVM’s machine pass pipeline under the new PM; the SSA requirement matches the implementation’s reliance on single virtual-register defs and fold-through-copy logic.

Risks:
- Header is minimal; behavioral constraints are implicit. Any pipeline misuse mainly comes from running it on non-SSA machine IR.

Study notes:
- Use this header only as the pass registration surface; all meaningful logic is in `SIFoldOperands.cpp`.
