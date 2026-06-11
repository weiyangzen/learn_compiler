# Research: sources/llvm-project/llvm/lib/Target/ARC/ARC.h

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARC.h`
- Purpose: Top-level ARC backend interface header exposing pass factory and pass-initialization entry points.
- Important symbols:
  - Pass creators: `createARCISelDag`, `createARCExpandPseudosPass`, `createARCOptAddrMode`, `createARCBranchFinalizePass`.
  - Initialization hooks: `initializeARCAsmPrinterPass`, `initializeARCDAGToDAGISelLegacyPass`.
  - Forward declarations for `ARCTargetMachine`, `FunctionPass`, `PassRegistry`.
- Dependencies and integration:
  - Includes `ARCMCTargetDesc.h` and `llvm/Target/TargetMachine.h`.
  - Used as the shared declaration surface between ARC backend implementation files and pass pipeline setup.
- Risks:
  - Thin interface only; correctness depends entirely on matching definitions elsewhere.
