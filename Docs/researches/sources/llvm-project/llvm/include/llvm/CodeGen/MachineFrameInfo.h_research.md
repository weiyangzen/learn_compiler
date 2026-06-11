# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineFrameInfo.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFrameInfo.h`
- Purpose: models the abstract machine stack frame before prologue/epilogue insertion finalizes concrete layout.
- Important symbols: `CalleeSavedInfo`; `SaveRestorePoints`; `MachineFrameInfo`; internal `StackObject` with offset/size/alignment plus many policy bits (`isImmutable`, `isSpillSlot`, `isStatepointSpillSlot`, `isCalleeSaved`, `StackID`, aliasing, extension flags, SSP layout); extensive APIs for creating fixed, spill, regular, and variable-sized objects; state for stack size, max alignment, call-frame size, frame-pointer policy, shrink-wrapping save/restore points, unsafe stack size, and several feature flags (`HasVarSizedObjects`, `HasStackMap`, `HasTailCall`, etc.).
- Dependencies/integration: used by nearly every backend phase after instruction selection; depends on `TargetFrameLowering`, `Register`, `MachineBasicBlock`, `AllocaInst`, `BitVector`; indexes are consumed through `MO_FrameIndex` operands and later resolved by PEI/frame lowering.
- Risks: object indexing is subtle because fixed objects use negative indices backed by an offset into a single `Objects` vector; dead objects are encoded by `Size == ~0ULL`; variable-sized objects by `Size == 0`; `HasTailCall` changes immutability semantics for fixed objects; stack IDs affect whether alignments contribute to `MaxAlignment`, so target-specific misuse can silently skew layout decisions.
- Study notes: this is one of the core MIR state containers. Learn the lifecycle: abstract object creation during lowering/RA, later offset assignment by PEI, then elimination of frame indices. The many boolean flags document ABI-sensitive corner cases better than most backend overviews.
