# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineSSAUpdater.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineSSAUpdater.h`
- Purpose: declares a utility for repairing SSA after unstructured machine transformations that replace one value with per-block alternative vregs.
- Important symbols: `MachineSSAUpdater` tracks per-block available values through opaque storage `AV`, remembers current `MachineRegisterInfo::VRegAttrs`, optional collection of inserted PHIs, and exposes `Initialize`, `AddAvailableValue`, `HasValueForBlock`, `GetValueAtEndOfBlock`, `GetValueInMiddleOfBlock`, and `RewriteUse`.
- Dependencies: `MachineRegisterInfo`, `Register`, forward declarations for basic blocks/instructions/operands, `TargetInstrInfo`.
- Integration role: helper for code duplication, edge/block splitting, and other MIR rewrites that would otherwise manually synthesize machine PHIs.
- Risks: `GetValueInMiddleOfBlock` handles the subtle case where a local definition appears after the use, so callers must choose end-of-block vs middle-of-block APIs correctly; debug-only rewrites may request `ExistingValueOnly` to avoid codegen mutation.
- Study notes: pair with machine PHI semantics and `MachineLoopUtils`/CFG transforms; the stored `VRegAttrs` shows it preserves both class/bank and LLT compatibility, not just raw register numbers.
