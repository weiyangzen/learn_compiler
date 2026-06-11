# Research: sources/llvm-project/clang/test/Sema/Inputs/XROS26.0.sdk/SDKSettings.json

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/XROS26.0.sdk/SDKSettings.json`
Purpose: mock visionOS/xrOS SDK metadata with both legacy and display naming. Important fields are `PlatformFamilyName: xrOS`, `PlatformFamilyDisplayName: visionOS`, recommended/min/default deployment targets, and parallel `visionOS_*` and `xrOS_*` version maps. Role: exercises newer Apple platform naming/version conversion paths; study note: the dual map names are the interesting bit.
