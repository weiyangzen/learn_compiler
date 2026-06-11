# Research: sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/Inputs/XROS1.0.sdk/SDKSettings.json

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/Inputs/XROS1.0.sdk/SDKSettings.json`
Purpose: synthetic SDK metadata describing xrOS/visionOS 1.0, including supported target triple fields and cross-platform version maps between iOS and xrOS/visionOS. Important configuration: `VersionMap` entries such as `iOS_visionOS`/`iOS_xrOS` mapping `17.1 -> 1.0`. Integration role: feeds availability inference tests under `-isysroot`. Risks/study notes: the mapping data is the behavior source for later availability diagnostics; changes here affect semantic results without code changes.
