# Research: sources/llvm-project/llvm/lib/Analysis/StaticDataProfileInfo.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/StaticDataProfileInfo.cpp`
- Purpose: classifies constants/global data as hot/cold/lukewarm using profile counts and optional data-access profiling/section prefixes.
- Important symbols: `AnnotateStringLiteralSectionPrefix`, `memprof::hasExplicitSectionName`, `memprof::getAnnotationKind`, `StaticDataProfileInfo::addConstantProfileCount`, `getConstantHotnessUsingProfileCount`, `getConstantSectionPrefix`, and the immutable wrapper pass.
- Dependencies/configuration: uses `ProfileSummaryInfo`, instruction-profile max-count clamping, module flag `EnableDataAccessProf`, and global variable section metadata/attributes.
- Integration role: helps downstream placement/annotation logic choose section prefixes like `"hot"` or `"unlikely"` for static data.
- Risks: deliberately avoids annotating declarations-for-linker, `llvm.`-prefixed globals, and user-sectioned globals. Private string literals may lack symbol-table coverage, making data-access profiling incomplete. Mixed PGO/data-access signals resolve to the hotter outcome conservatively.
- Study notes: hotness is represented as section-prefix strings, not just enums, and empty string means “no special section”.
