# Research: sources/llvm-project/llvm/include/llvm/Analysis/StaticDataProfileInfo.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/StaticDataProfileInfo.h`
Purpose: tracks profile counts and hotness classification for static-data constants, with memprof-oriented section-prefix annotation support. Important symbols: `memprof::AnnotationKind`, `getAnnotationKind`, `IsAnnotationOK`; `StaticDataProfileInfo` maps `Constant*` to counts or “seen without counts,” exposes `addConstantProfileCount`, `getConstantProfileCount`, hotness enum `StaticDataHotness`, `getConstantHotnessUsingProfileCount`, `getSectionHotnessUsingDataAccessProfile`, `getConstantSectionPrefix`; legacy wrapper `StaticDataProfileInfoWrapperPass`. Dependencies are `ProfileSummaryInfo`, `GlobalVariable`, `DenseMap/Set`, and immutable-pass infrastructure, so backend/codegen passes can query profile-guided section placement. Risks/study notes: tracked constants are intentionally restricted to local-linkage data and annotation-eligible globals; callers must handle `std::optional` count absence distinctly from coldness.
