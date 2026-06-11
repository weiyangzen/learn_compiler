# Research: sources/llvm-project/llvm/include/llvm/TextAPI/TextAPIError.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/TextAPIError.h`
Purpose: TextAPI-specific `llvm::Error` payload. Important symbols: `TextAPIErrorCode` enum, `TextAPIError` fields `EC` and `Msg`, and overrides `log`/`convertToErrorCode`. Dependencies: LLVM error infrastructure. Integration role: typed failure channel for TextAPI readers/writers/transformations. Risks/study notes: only a small fixed code set is exposed here; exact mapping to `std::error_code` lives in implementation.
