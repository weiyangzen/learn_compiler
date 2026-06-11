# Research: sources/llvm-project/clang/lib/Lex/TokenLexer.cpp

Source group: `group-004950-3dd4e21ab13e`
Grouped report: `Docs/researches/groups/group-004950-3dd4e21ab13e_research.md`

## `sources/llvm-project/clang/lib/Lex/TokenLexer.cpp`
- Purpose: implements `TokenLexer`, the engine that lexes from macro bodies or synthetic token streams, expands macro arguments, performs token pasting/stringification, and remaps source locations for diagnostics and replay.
- Important symbols: the two `Init` overloads set up macro-backed vs raw token-stream lexing; `destroy` releases owned argument/token state; `ExpandFunctionArguments` performs macro-argument substitution including `#`, `##`, variadics, GNU/MSVC comma elision, and `__VA_OPT__`; `Lex` returns the next expanded token and can recurse into identifier handling; `pasteTokens` re-lexes concatenated spellings; `updateLocForMacroArgTokens` / `updateConsecutiveMacroArgTokens` compress macro-arg source locations into expansion chunks.
- Dependencies: `Preprocessor`, `MacroInfo`, `MacroArgs`, `Lexer`, `SourceManager`, diagnostics, `LangOptions`, and token/identifier abstractions. The file also depends on Clang’s delayed macro-token cache via `PP.cacheMacroExpandedTokens`.
- Integration role: this is a central preprocessor execution path. It bridges raw stored macro tokens to parser-visible tokens, preserving expansion provenance, handling dialect-specific extensions, and feeding identifiers back through `Preprocessor::HandleIdentifier`.
- Risks: this code mixes standard C99/C23/C++20 rules with GNU and MSVC compatibility branches, so regressions tend to be dialect-specific; `__VA_OPT__` placeholder handling and comma elision are subtle; token pasting re-lexes scratch buffers and must preserve diagnostics/source ranges; the source-location chunking helpers are performance-sensitive and explicitly manage SLoc address-space pressure.
- Study notes: `Lex` only disables a macro after function-like argument pre-expansion is done; pasted identifiers are reclassified from `raw_identifier` via `LookUpIdentifierInfo`; invalid pastes can downgrade to extensions in Microsoft mode, including the `/##/` comment-paste behavior.
