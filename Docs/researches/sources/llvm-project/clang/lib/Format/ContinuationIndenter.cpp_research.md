# Research: sources/llvm-project/clang/lib/Format/ContinuationIndenter.cpp

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/ContinuationIndenter.cpp`
- Purpose: implements the main continuation-formatting engine. It decides whether a token stays on the current line or moves to a new line, computes indentation/alignment state, reformats raw strings, and invokes breakable-token logic for comments/strings.
- Important symbols: `ContinuationIndenter`, `RawStringFormatStyleManager`, `IndentationAndAlignment`, `ParenState`, and `LineState`. Helper functions encode many style-specific rules: `getLengthToMatchingParen`, `mustBreakBinaryOperation`, `opensProtoMessageField`, `getRawStringDelimiter`, `getCanonicalRawStringDelimiter`, `getEnclosingFunctionName`.
- Core flow: `getInitialState()` seeds formatting state; `canBreak()` and `mustBreak()` decide legal/mandatory wraps; `addTokenToState()` delegates to `addTokenOnCurrentLine()` or `addTokenOnNewLine()`; `moveState*` functions maintain the paren/fake-paren stack; `handleEndOfLine()` calls `breakProtrudingToken()` or raw-string reformatting when a token itself overflows.
- Token-breaking integration: `createBreakableToken()` chooses `BreakableStringLiteral`, `BreakableStringLiteralUsingOperators`, `BreakableBlockComment`, or `BreakableLineCommentSection`; `breakProtrudingToken()` then measures, splits, compresses whitespace, optionally reflows comment lines, and updates penalties/state.
- Dependencies: `BreakableToken.h`, `FormatInternal.h`, `FormatToken.h`, `WhitespaceManager.h`, `SourceManager`, `OperatorPrecedence`, `TokenKinds`, `FormatStyle`, internal raw-string reformatter (`internal::reformat`), and regex/raw-string format tables.
- Risks: this file is dense policy code with many language/style branches (C++, ObjC, JS/TS, Java, C#, Verilog, Proto, TableGen, preprocessor handling). State interactions between `ParenState` flags (`BreakBeforeParameter`, `NoLineBreak`, `ContainsUnwrappedBuilder`, conditional alignment state, etc.) are a high-regression area. Raw-string delimiter rewriting also has correctness constraints around suffix collisions.
