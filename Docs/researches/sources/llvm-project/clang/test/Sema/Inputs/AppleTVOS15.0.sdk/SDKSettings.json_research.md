# Research: sources/llvm-project/clang/test/Sema/Inputs/AppleTVOS15.0.sdk/SDKSettings.json

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/AppleTVOS15.0.sdk/SDKSettings.json`
Purpose: mock Apple SDK metadata for tvOS 15.0. Important configuration includes `SupportedTargets.appletvos`, arch list, deployment target min/max/defaults, and the `VersionMap` between `tvOS_iOS` and `iOS_tvOS`. Integration role: driver/sema tests that consume synthetic SDK settings for platform-name and deployment-version logic; risk is stale version data rather than code behavior.
