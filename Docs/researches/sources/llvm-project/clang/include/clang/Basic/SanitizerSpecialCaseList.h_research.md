# Research: sources/llvm-project/clang/include/clang/Basic/SanitizerSpecialCaseList.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/SanitizerSpecialCaseList.h`
- Purpose: extends LLVM `SpecialCaseList` with sanitizer-mask-aware section matching through `SanitizerSpecialCaseList`, including blame reporting via `(FileIdx, LineNo)`.
- Dependencies/integration/risk: depends on `Sanitizers.h`, LLVM VFS, and `llvm::SpecialCaseList::Section`; integration point is ignorelist/allowlist matching for sanitizer selection logic. Risk is hidden initialization ordering: `createSanitizerSections()` must align textual section names with `SanitizerMask` bits, or matches/blame data become misleading.
