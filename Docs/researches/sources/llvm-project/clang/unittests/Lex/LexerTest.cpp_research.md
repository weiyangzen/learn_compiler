# Research: sources/llvm-project/clang/unittests/Lex/LexerTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/Lex/LexerTest.cpp`
- Purpose: broad regression/behavior suite for `clang::Lexer`, `Preprocessor`, macro-expansion source mapping, token splitting, header-guard detection, raw lexing, token navigation, and HLSL/pp-adjacent utility APIs.
- Important symbols: `LexerTest` fixture builds `FileManager`/`SourceManager`/`TargetInfo`/`Preprocessor`; helpers `CreatePP`, `Lex`, `CheckLex`, `MainFileIsMultipleIncludeGuarded`, `getSourceText`.
- Key coverage: `Lexer::getSourceText`, `makeFileCharRange`, `isAtStart/EndOfMacroExpansion`, `getImmediateMacroName`, `SplitToken`, `Stringify`, `findNextToken`, `findPreviousToken`, `GetBeginningOfToken`, `findEndOfIdentifierContinuation`, `ComputePreamble`, `getRawToken`, include-guard recognition.
- Dependencies: heavy on `clang/Lex/*`, `clang/Basic/*`, token kinds, `MacroArgs`/`MacroInfo`, `llvm::Annotations`, gtest/gmock.
- Integration role: validates lexer/preprocessor contracts relied on by parser, diagnostics, macro tooling, source-to-source tools, and module/preamble infrastructure.
- Risks/study notes: many assertions depend on exact token indices and exact source-location semantics, so these tests are sensitive to lexer/preprocessor internal changes; notable edge cases include split `>>`, escaped newlines, token-paste ranges, multi-macro expansion boundaries, and memory/file-ID bookkeeping for predefines.
