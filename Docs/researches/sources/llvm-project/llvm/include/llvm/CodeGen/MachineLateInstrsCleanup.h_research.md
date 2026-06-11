# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineLateInstrsCleanup.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLateInstrsCleanup.h`
- Purpose: declares a late cleanup pass for already-allocated machine instructions.
- Important symbols: `MachineLateInstrsCleanupPass::run`; `getRequiredProperties()` returns `MachineFunctionProperties().setNoVRegs()`.
- Dependencies: new machine pass manager only.
- Integration role: acts as a late-stage canonicalization/sanitation pass and advertises that it expects physical-register-only MIR.
- Risks: the `NoVRegs` precondition is the key contract; running it too early should trip property verification in debug configurations.
- Study notes: pair with `MFPropsModifier` in `MachinePassManager.h` to see how required properties are enforced.
