# Research: sources/llvm-project/llvm/include/llvm/Analysis/TargetLibraryInfo.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetLibraryInfo.h`
Purpose: the main interface describing recognized library functions, their availability, ABI details, vector mappings, and per-function `nobuiltin` restrictions. Important symbols: `VecDesc` for scalar↔vector mapping metadata; generated `LibFunc` enum from `TargetLibraryInfo.inc`; `TargetLibraryInfoImpl` storage (`AvailableArray`, `CustomNames`, vector/scalar descriptor tables, i32 extension flags, `SizeOfInt`) with APIs for lookup, availability overrides, vector-library population, type validation, `wchar_t`/`size_t` sizing, and calling-convention compatibility; lightweight `TargetLibraryInfo` wrapper layering function attributes over module baseline; new/legacy pass wrappers. Dependencies are wide: module/function IR, triples, attribute lists, system libraries, generated `.inc` tables, and vectorization metadata. Risks/study notes: availability is encoded as 2-bit packed state, function-level `no-builtins` can diverge across inline boundaries, and ABI helpers for i32 sign/zero extension are target-sensitive and easy to misuse if callers assume C ABI defaults.
