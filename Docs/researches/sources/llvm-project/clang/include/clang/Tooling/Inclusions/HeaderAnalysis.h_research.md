# Research: sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderAnalysis.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderAnalysis.h`
- Declares utilities for reasoning about include/header properties: self-containedness, presence of `#import`, and IWYU pragma parsing.
- `isSelfContainedHeader` depends on `FileEntryRef`, `SourceManager`, and `HeaderSearch`; `parseIWYUPragma` intentionally consumes raw null-terminated text instead of `StringRef`.
- Risk/study note: self-containedness may scan source heuristically for “don’t include me” patterns, so this is not a trivial metadata query.
