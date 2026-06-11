# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUReserveWWMRegs.cpp

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUReserveWWMRegs.cpp`
- Purpose: machine-function pass that marks WWM-allocated physical VGPRs as reserved before the later per-thread VGPR allocation pipeline.
- Important symbols:
  - `AMDGPUReserveWWMRegs::run`: scans for `SI_SPILL_S32_TO_VGPR` and `SI_RESTORE_S32_FROM_VGPR`, extracts the physical WWM register operand, and calls `SIMachineFunctionInfo::reserveWWMRegister`.
  - After reservation, it clears `isRenamable` on all machine operands touching those registers and calls `clearNonWWMRegAllocMask()`.
  - Both legacy and new PM pass wrappers are provided.
- Dependencies/configuration:
  - Uses `SIMachineFunctionInfo`, `MachineFunctionPass`, `VirtRegMap`, and AMDGPU opcode definitions.
  - Assumes this runs after WWM regalloc, when affected regs are already physical.
- Integration role:
  - Bridges two register-allocation phases: it preserves WWM-specific allocations so the subsequent VGPR allocator does not reuse them.
  - The renamable-bit cleanup is important because reserved physical registers cannot remain renamable.
- Risks:
  - Pass correctness depends on pipeline ordering; if run too early, the `assert(Reg.isPhysical())` would fail.
  - It keys off only two opcodes, so any future WWM spill/restore opcode variants must be added here.
  - `PreservedAnalyses::all()` in the new PM wrapper hides the fact that some downstream cached register-allocation-style state may conceptually need invalidation; the file even notes `RegisterClassInfo` as a TODO.
- Study notes:
  - This is a small but pipeline-critical pass. The interesting state lives in `SIMachineFunctionInfo`, not here.
