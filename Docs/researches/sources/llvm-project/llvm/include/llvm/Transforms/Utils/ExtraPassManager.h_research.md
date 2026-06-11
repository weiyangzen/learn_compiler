# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ExtraPassManager.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ExtraPassManager.h`
- Purpose: opt-in pass managers that run extra function/loop passes only if a marker analysis has been preserved.
- Important symbols/config: marker analysis template `ShouldRunExtraPasses<MarkerTy>`, `ExtraFunctionPassManager<MarkerTy>`, `ExtraLoopPassManager<MarkerTy>`.
- Dependencies/integration: plugs into new PM function and loop analysis invalidation rules; passes request extra work by preserving `MarkerTy`.
- Risks/study notes: managers always `abandon<MarkerTy>()` after running, making the trigger one-shot per pass boundary; marker invalidation is purely preservation-based, not value-based.
