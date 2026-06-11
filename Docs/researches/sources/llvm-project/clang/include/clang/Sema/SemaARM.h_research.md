# Research: sources/llvm-project/clang/include/clang/Sema/SemaARM.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaARM.h`
- Purpose: ARM/AArch64 semantic checker for builtin calls, immediates, target-version attributes, alias attributes, interrupt-like attrs, and SVE/SME type compatibility.
- Important symbols: `ArmStreamingType`, builtin check entrypoints for Neon/MVE/SVE/SME/CDE/AArch64, immediate-check helpers using `tuple` ranges, alias validators, `checkTargetVersionAttr`, `checkTargetClonesAttr`, and `checkSVETypeSupport`.
- Dependencies: directly depends on `TargetInfo`, `QualType`, `StringRef`, `SmallVectorImpl`, `StringMap<bool>` feature maps, and parsed attributes.
- Integration/risk/study notes: the API surface is broad and policy-heavy, so behavior is split between ISA-specific argument validation and attribute normalization; the main risk is duplicated or drifting rules across similar builtin families and streaming-mode checks.
