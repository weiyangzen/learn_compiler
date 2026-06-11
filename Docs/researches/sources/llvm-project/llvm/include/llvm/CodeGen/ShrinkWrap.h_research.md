# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ShrinkWrap.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ShrinkWrap.h`
- Purpose: declares the machine-function pass for shrink wrapping, i.e. moving prologue/epilogue work into colder/necessary regions.
- Important symbols: `ShrinkWrapPass::run` and `getRequiredProperties()`, which requires `NoVRegs`.
- Integration role: this is a post-RA style pass operating on physical-register machine code, coordinated with target frame lowering hooks like `enableShrinkWrapping`, `canUseAsPrologue`, and `canUseAsEpilogue`.
- Risk: property gate is important; running before virtual registers are eliminated would violate assumptions.
- Study note: pair this with `TargetFrameLowering` to see target opt-in and constraints.
