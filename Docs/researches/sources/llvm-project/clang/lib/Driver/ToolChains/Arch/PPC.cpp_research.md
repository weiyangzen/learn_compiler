# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/PPC.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/PPC.cpp`
Purpose: implements PowerPC driver helpers for assembler mode selection, target feature toggles, float ABI, GOT pointer mode, and AIX-specific validations. Important symbols: `getPPCAsmModeForCPU`, `getPPCTargetFeatures`, `getPPCReadGOTPtrMode`, `getPPCFloatABI`, and `hasPPCAbiArg`; dependencies include `CommonArgs::handleTargetFeaturesGroup`, the triple, and host/platform checks. Integration role: combines generic PPC feature-group handling with AIX policy such as TLS-model restrictions, `+modern-aix-as`, and `+use-ptrgl-helper`. Risks/study notes: many checks are AIX-only and rely on section-splitting defaults; float ABI is effectively hard by default; feature behavior depends partly on external grouped options not shown here.
