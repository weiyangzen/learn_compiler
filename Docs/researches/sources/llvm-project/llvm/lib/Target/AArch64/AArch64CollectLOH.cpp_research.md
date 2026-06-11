# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CollectLOH.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CollectLOH.cpp`

Purpose: collects Mach-O Linker Optimization Hint sequences at the end of codegen and stores them in `AArch64FunctionInfo` for later asm/object emission.

Important symbols/configuration:
- Predicate helpers classify LOH-eligible defs/uses: `canAddBePartOfLOH`, `canDefBePartOfLOH`, `isCandidateStore`, `isCandidateLoad`, `supportLoadFromLiteral`.
- `mapRegToGPRIndex` compresses tracked GPRs into 31 slots.
- `LOHInfo` is the per-register backward dataflow state: candidate kind, user multiplicity, `MI0`/`MI1`, `LastADRP`.
- Core state transitions live in `handleUse`, `handleClobber`, `handleMiddleInst`, `handleADRP`, `handleNormalInst`.
- Supports both legacy and new PM pass entrypoints.

Dependencies/integration:
- Uses `AArch64FunctionInfo::addLOHDirective` to record `MCLOH_*` directives.
- Relies on physical-register machine code (`getRequiredProperties().setNoVRegs()`).
- Basic-block-local backward scan seeds state from successors’ live-ins to conservatively model cross-block uses.

Risks:
- Tracking is limited to GPR physregs and local block walks; comments explicitly note incomplete liveness handling, especially for `MCLOH_AdrpAddLdr`.
- Some safety checks are heuristic, e.g. requiring `areInstructionsConsecutive` instead of full interference analysis.
- `handleADRP` emits `MCLOH_AdrpAdrp` based on `LastADRP` in same register without broader alias reasoning.

Study notes:
- The pass is information-only: both pass managers report preserved analyses/all.
- The state machine upgrades chains like `ADRP -> ADD -> LDR/STR` or `ADRP -> GOT LDR -> LDR/STR`, and also records redundant `ADRP` pairs.
