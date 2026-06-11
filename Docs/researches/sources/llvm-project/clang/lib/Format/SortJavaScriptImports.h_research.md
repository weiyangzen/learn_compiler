# Research: sources/llvm-project/clang/lib/Format/SortJavaScriptImports.h

Source group: `group-004911-3b0fdb65c178`
Grouped report: `Docs/researches/groups/group-004911-3b0fdb65c178_research.md`

## `sources/llvm-project/clang/lib/Format/SortJavaScriptImports.h`
- Purpose: declares the public entry point for ES6 import/export sorting.
- Important symbols:
  - `sortJavaScriptImports(const FormatStyle &, StringRef Code, ArrayRef<tooling::Range>, StringRef FileName)`: returns replacements and promises monotonic non-decreasing output length.
- Dependencies:
  - Only includes `clang/Format/Format.h`, keeping consumers decoupled from analyzer internals.
- Integration role: external API boundary used by clang-format callers that want JS import sorting without knowing about `TokenAnalyzer`.
- Risks:
  - The length-growth constraint is a non-obvious API behavior driven by downstream range-management limitations in the implementation.
- Study notes:
  - The header is intentionally minimal; all interesting semantics are enforced in the `.cpp`.
