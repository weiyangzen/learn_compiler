# Research: sources/llvm-project/clang/test/Sema/attr-availability.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability.c`
Purpose: general availability regression suite for warnings/errors, unknown platforms, message text, partial-availability flow analysis, redeclaration conflicts, misuse on blocks, and enum-constant propagation of deprecated/unavailable state. Important symbols are `ATSFontGetName`, `ATSFontGetPostScriptName`, `PartiallyAvailable`, `PartialEnum`, `f4`..`f8`, globals `x/x2`, and enums `Original`, `AllDeprecated`, `AllUnavailable`, `User*`. Dependencies are Apple availability logic plus optional `-Wpartial-availability`. Integration role: broad umbrella test for the availability attribute system beyond one platform-specific file. Risks/study notes: includes known note-location limitation for redeclarations; conditional availability guarding is flow-sensitive but intentionally not for bitwise negation.
