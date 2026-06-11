# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCTargetDesc.h

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCTargetDesc.h`
- **Purpose / symbols:** Public-ish declaration surface for this target-description component: factory functions, object-writer creators, streamer hooks, and `AArch64_MC` helpers like `isHForm`, `isQForm`, and `isFpOrNEON`. It also publishes generated enum namespaces for registers, opcodes, and subtargets.
- **Dependencies / integration:** Included by many AArch64 MC-side sources to access shared factories and symbolic enums. The generated `AArch64Gen*Info.inc` includes make this header the anchor for target-specific numeric identities.
- **Risks / study notes:** Because it exposes generated enums and factory signatures, it is sensitive to include-order and ODR assumptions. The small `OperandType` enum extends MC operand typing and is relevant when reading TableGen-generated instruction descriptors.
