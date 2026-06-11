# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.h`
Purpose: declares AVR’s `BasicTTIImplBase` specialization.
Important symbols/configuration: stores `AVRSubtarget *ST` and `AVRTargetLowering *TLI`; constructor binds them from `AVRTargetMachine`.
Dependencies: `AVRSubtarget`, `AVRTargetMachine`, `BasicTTIImpl`.
Integration role: adapter layer exposing AVR-specific answers to generic optimizer queries.
Risks: only `isLSRCostLess()` is overridden here; all other behavior falls back to generic/basic TTI defaults.
Study notes: useful for locating where to add more AVR-specific optimizer hooks.
