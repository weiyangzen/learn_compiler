# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/StripSymbols.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/StripSymbols.h`
- Purpose: family of stripping passes for symbols, non-debug symbols, debug declares, dead debug info, and dead CG profile metadata.
- Important symbols: `StripSymbolsPass`, `StripNonDebugSymbolsPass`, `StripDebugDeclarePass`, `StripDeadDebugInfoPass`, `StripDeadCGProfilePass`.
- Dependencies/integration: module passes used for size reduction, obfuscation-like stripping, or metadata cleanup.
- Risks/study notes: comments emphasize readability loss; these are semantically “cleanup/erase” passes, so pipeline placement should be late unless later passes do not need names/debug/profile metadata.
