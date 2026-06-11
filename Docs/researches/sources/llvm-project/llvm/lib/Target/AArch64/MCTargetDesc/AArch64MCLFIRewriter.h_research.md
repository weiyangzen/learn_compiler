# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCLFIRewriter.h

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCLFIRewriter.h`
- **Purpose / symbols:** Declares the AArch64 subclass of `MCLFIRewriter`, documenting the reserved-register contract and exposing `rewriteInst` plus helper routines for emission and specialized rewrites.
- **Dependencies / integration:** Sits at the boundary between generic MC LFI support and AArch64-specific instruction semantics; it needs `MCInstrInfo`, `MCRegisterInfo`, and the target opcode/register universe.
- **Risks / study notes:** The header’s comments are part of the threat model: callers and maintainers need the exact meaning of reserved registers. If rewrite coverage expands, this interface likely grows in lockstep with the implementation and size-model logic outside this subset.
