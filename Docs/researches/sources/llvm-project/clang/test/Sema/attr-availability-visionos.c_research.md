# Research: sources/llvm-project/clang/test/Sema/attr-availability-visionos.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-visionos.c`
Purpose: validates visionOS/xros naming behavior, app-extension availability, `__builtin_available` platform recognition, and call-site diagnostics. Important symbols are `xros_unavail`, `xros_ext_unavail`, `visionos_ext_unavail`, `visionos_introduced_1`, `visionos_introduced_1_1`, and `use/use2`. Dependencies are visionOS triple and application-extension mode. Integration role: covers the transition period where legacy `xros` spellings produce warnings but still map for diagnostics. Risks/study notes: `__builtin_available(xrOS ...)` and `xros_app_extension` are explicitly rejected platform names.
