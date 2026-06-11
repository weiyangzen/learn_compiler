# Research: sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/infer-ios-availability.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/infer-ios-availability.c`
Purpose: tests inference of xrOS availability from iOS and iOS-app-extension attributes using the SDK version map. Important symbols: functions annotated with `introduced`, `deprecated`, `obsoleted`, and `unavailable`; `XROS2` toggles behavior for a newer target triple. Integration role: semantic regression coverage for platform availability remapping. Risks/study notes: this is sensitive to version-map policy, especially unmapped future versions turning into “not available” or `.99` upper-bound behavior.
