# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMMachineFunctionInfo.h

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMMachineFunctionInfo.h`
- Purpose: declares `ARMFunctionInfo`, the ARM backend’s `MachineFunctionInfo` payload, plus MIR YAML mapping type.
- Important symbols/config:
  - Mode/security flags: `isThumb`, `hasThumb2`, `IsCmseNSEntry`, `IsCmseNSCall`, `SignReturnAddress`, `SignReturnAddressAll`, `BranchTargetEnforcement`.
  - Frame-layout bookkeeping: arg-save sizes, return-reg count, stack-frame flags, LR spill, frame-pointer spill offset, several callee-save area offsets/sizes, aligned DPR count, varargs frame index.
  - Backend bookkeeping: `CPEClones`, `CoalescedWeights`, `PromotedGlobals`, `PromotedGlobalsIncrease`, EH prologue remap maps, `PreservesR0`, `HasITBlocks`, `IsSplitCSR`.
  - API includes getters/setters, PIC label UID generation, constant-pool promotion marking, and `shouldSignReturnAddress(bool SpillsLR)`.
- Dependencies:
  - Depends on LLVM CodeGen MIR YAML mapping support and ARM subtarget initialization.
  - Uses `DenseMap`, `SmallPtrSet`, `GlobalVariable`, `MachineBasicBlock`, `MachineFunction`.
- Integration role:
  - Central shared state object for many ARM passes and emitters.
  - MIR YAML support exposes `isLRSpilled` via `yaml::MappingTraits`.
- Risks:
  - Large mutable state surface; correctness depends on many other passes updating the right flags/sizes consistently.
  - Comments indicate some fields are ABI/layout sensitive; misuse would affect prologue/epilogue generation and unwind/security behavior.
  - There are a few obvious comment typos (`fucntion`, `increasedby`) but no semantic impact.
- Study notes:
  - The class mixes ABI frame layout, optimization bookkeeping, and security attributes; it is not limited to frame lowering despite the name.
  - `shouldSignReturnAddress()` encodes the “all vs only when LR spills” policy cleanly and is referenced by later passes.
