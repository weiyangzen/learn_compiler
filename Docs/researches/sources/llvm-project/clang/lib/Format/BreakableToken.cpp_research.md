# Research: sources/llvm-project/clang/lib/Format/BreakableToken.cpp

Source group: `group-004908-8da2ce91e531`
Grouped report: `Docs/researches/groups/group-004908-8da2ce91e531_research.md`

## `sources/llvm-project/clang/lib/Format/BreakableToken.cpp`
- Purpose: implements token-specific line breaking/reflow for clang-format: string literals, block comments, and grouped line comments. It supplies the concrete behavior used when a token itself protrudes past the column limit.
- Important logic: `getCommentSplit()` and `getStringSplit()` choose split points with encoding/tab awareness and language-specific exclusions; `switchesFormatting()` detects `clang-format on/off`; `mayReflowContent()` blocks reflow for pragmas, bullets, TODO/FIXME-style lines, numbered lists, and escaped continuations.
- Core classes implemented: `BreakableStringLiteral`, `BreakableStringLiteralUsingOperators`, `BreakableComment`, `BreakableBlockComment`, `BreakableLineCommentSection`. Key methods are `getSplit`, `insertBreak`, `compressWhitespace`, `getReflowSplit`, `reflow`, `adaptStartOfLine`, and `updateAfterBroken`.
- Dependencies: `BreakableToken.h`, `ContinuationIndenter.h` for surrounding formatting flow, `FormatStyle`, `WhitespaceManager`, `FormatToken`, `encoding::*` helpers, `llvm::Regex`, `llvm::StringSet`, and debug logging.
- Integration role: this is the “edit executor” for intra-token formatting. `ContinuationIndenter::breakProtrudingToken()` creates these objects and drives them; each implementation converts formatting decisions into `WhitespaceManager` replacements.
- Risks: behavior is heavily heuristic and language-conditional (JavaScript tags, Verilog string joining, Javadoc indentation, comment prefix normalization). Several comments note limitations, especially tabs in compressed whitespace and special-case decoration handling. Small changes can alter many formatter edge cases.
