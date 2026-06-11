# Research: sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/AArch64TargetInfo.h

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/AArch64TargetInfo.h`
Purpose: declares the exported AArch64 `Target` accessors used by the registration unit and other target wiring. Important symbols are just the five `getThe*Target()` declarations. Integration/risk/study notes: minimal ABI-facing header; any new AArch64 target variant needs a declaration here plus matching definition/registration elsewhere.
