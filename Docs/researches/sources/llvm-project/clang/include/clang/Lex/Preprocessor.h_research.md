# Research: sources/llvm-project/clang/include/clang/Lex/Preprocessor.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/Preprocessor.h`

- **Purpose:** Main public interface and state container for Clang preprocessing: token lexing, macro expansion, include/module handling, pragma dispatch, conditional evaluation, PCH/preamble replay, code completion hooks, and preprocessing statistics.
- **Important symbols / deps:** Large dependency surface includes diagnostics, language/target options, `HeaderSearch`, `Lexer`, `TokenLexer`, `MacroInfo`, `ModuleLoader`, `PPCallbacks`, `PreprocessingRecord`, and `PPEmbedParameters`. Key internal structures include `MacroState`/`MacroMap` for macro history plus module visibility, `IncludeMacroStack` for file/macro nesting, token caching/backtracking machinery, `PreambleConditionalStackStore`, module-state machines (`StdCXXImportSeq`, `TrackGMF`, `ModuleDeclSeq`), and annotation/unsafe-buffer region tracking.
- **Integration role:** This header is the hub that ties lexer output to the rest of the frontend. It owns builtin identifiers, registered pragmas/comment handlers, the active callback chain, optional preprocessing recorder, header inclusion state, and external sources. Methods like `Lex`, `EnterSourceFile`, `EnterMacro`, `HandleDirective`, `HandleIdentifier`, `LookupFile`, `HandleIncludeDirective`, and `EvaluateDirectiveExpression` are the visible coordination points.
- **Risks / study notes:** Complexity and mutable global-ish state are the main risk: macro expansion flags, backtracking caches, lexer-stack transitions, module visibility, and preamble replay all interact. Many invariants are encoded only by booleans and comments (`LexLevel`, `DisableMacroExpansion`, `ParsingIfOrElifDirective`, `SkippingExcludedConditionalBlock`), so implementation review should focus on reentrancy and state restoration paths. Newer features visible here include `#embed`, C++20 module/import tracking, safe-buffer opt-out regions, and standard library version probing.
