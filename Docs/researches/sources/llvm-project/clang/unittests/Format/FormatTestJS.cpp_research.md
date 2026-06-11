# Research: sources/llvm-project/clang/unittests/Format/FormatTestJS.cpp

Source group: `group-006120-8904c27df671`
Grouped report: `Docs/researches/groups/group-006120-8904c27df671_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestJS.cpp`
- Purpose: large JavaScript/TypeScript formatter regression suite for `clang::format::reformat`, covering comments, operators, literals, modules, classes, decorators, async/generators, template strings, regexes, TypeScript syntax, and newer JS operators.
- Important symbols/configuration: `FormatTestJS` defines `format(...)`, `getGoogleJSStyleWithColumns(...)`, and two `verifyFormat(...)` overloads. Tests frequently mutate `FormatStyle` fields such as `ColumnLimit`, `AlignOperands`, `BreakBeforeBinaryOperators`, `InsertTrailingCommas`, `AllowShortFunctionsOnASingleLine`, `AllowShortLambdasOnASingleLine`, `JavaScriptWrapImports`, `JavaScriptQuotes`, `AlignConsecutiveDeclarations`, `AlignConsecutiveAssignments`, and `BreakAfterOpenBracketFunction`.
- Dependencies: `FormatTestUtils.h` for `test::messUp`, `clang/Format/Format.h` for `FormatStyle` and `reformat`, `tooling::Range`/`Replacements`, LLVM debug logging, and GoogleTest. This file exercises formatter APIs directly rather than parser frontends.
- Integration role: acts as the main behavior contract for JS/TS language mode (`LK_JavaScript`). The breadth suggests many formatter heuristics are validated here: ASI safety, token classification (`in`, regex literals, `async`, `as`, `is`), comment reflow, and TS-specific constructs like unions, interfaces, decorators, private fields, non-null assertions, nullish coalescing, optional chaining, and conditional types.
- Risks: many tests are heuristic-sensitive and encode current quirks, not always ideal output. Visible `FIXME`s call out known weak spots: block comment length counting, poor wrap points before `function() {` / `() => {`, template-string crash history, and some ASI-driven formatting compromises. Changes in token annotation or line breaking could cause wide regressions.
- Study notes: useful anchor areas are `JSDocComments`, `WrapRespectsAutomaticSemicolonInsertion`, `RegexLiteralClassification`, `TemplateStrings`, `TypeAnnotations`, `Modules`, and alignment/trailing-comma tests; together they map most formatter edge cases for JS/TS.
