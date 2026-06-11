# Research: sources/llvm-project/clang/include/clang/Analysis/AnnexKDetection.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/AnnexKDetection.h`
- Purpose: declares a utility that decides whether C11 Annex K bounds-checking interfaces are available in the current translation unit.
- Important symbols: `analysis::isAnnexKAvailable(Preprocessor *, const LangOptions &)`.
- Dependencies/integration: uses preprocessor macro state plus language options; intended for analyses that need to know whether safer Annex K libc APIs are available.
- Risks/study notes: the documented contract is exact: C11 mode, `__STDC_LIB_EXT1__`, and `__STDC_WANT_LIB_EXT1__ == 1`.
