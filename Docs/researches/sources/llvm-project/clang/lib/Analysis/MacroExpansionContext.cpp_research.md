# Research: sources/llvm-project/clang/lib/Analysis/MacroExpansionContext.cpp

Source group: `group-004848-71869d561778`
Grouped report: `Docs/researches/groups/group-004848-71869d561778_research.md`

## `sources/llvm-project/clang/lib/Analysis/MacroExpansionContext.cpp`
- Purpose: records macro expansion source ranges and reconstructs the expanded token text seen by the preprocessor.
- Important symbols: `detail::MacroExpansionRangeRecorder` hooks `PPCallbacks::MacroExpands`; `MacroExpansionContext::registerForPreprocessor()` also installs a token watcher; `ExpansionRanges` maps expansion start locations to source end locations; `ExpandedTokens` accumulates emitted token spellings per expansion site.
- Dependencies: `Preprocessor`, `SourceManager`, `Lexer::getSourceText`, `Token`, LLVM debug streams/sorting.
- Integration role: bridges preprocessing events into later analysis/debugging APIs via `getExpandedText()` and `getOriginalText()`.
- Risks: whitespace/newline fidelity is explicitly incomplete; `_Pragma`/annotation tokens are ignored; long tokens can degrade to `"<too long token>"`; lookups reject `MacroID` inputs; correctness depends on `MacroExpansionContext` outliving installed PP callbacks/watcher.
- Study notes: key normalization is `SM.getExpansionLoc(...)`; range end handling is manual and includes the final character via `getLocWithOffset(1)`.
