# Research: sources/llvm-project/llvm/include/llvm/Support/ModRef.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ModRef.h`
Purpose: models memory effects and pointer capture in a compact, composable form. Important symbols: bitmask enum `ModRefInfo`; `MemoryEffectsBase<LocationEnum>` and alias `MemoryEffects`; per-location categories like `ArgMem`, `InaccessibleMem`, `ErrnoMem`, `Other`, target memory slots; `CaptureComponents` and `CaptureInfo`. Dependencies: `BitmaskEnum.h`, `Sequence.h`, `Compiler.h`, `raw_ostream`. Integration role: common representation for instruction/function memory behavior and capture attributes, used by optimization/alias analyses and IR attribute plumbing. Risks/study notes: `MemoryEffectsBase` packs two bits per location into an integer encoding, so serialized attribute semantics are tightly coupled to enum ordering; target-specific locations are currently fixed to two slots here; reviewers should watch for confusion between union/intersection of effect summaries and “more/less conservative” meaning.
