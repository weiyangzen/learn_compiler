# Research: sources/llvm-project/clang/unittests/Format/FormatTestCSharp.cpp

Source group: `group-006119-9ce67d254c29`
Grouped report: `Docs/researches/groups/group-006119-9ce67d254c29_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestCSharp.cpp`

Purpose: regression and behavior test suite for clang-format’s C# mode. It exercises tokenization/parsing-sensitive constructs and style-option interactions specific to `FormatStyle::LK_CSharp`.

Important symbols/configuration:
- `FormatTestCSharp : FormatTestBase`: overrides `getDefaultStyle()` to `getMicrosoftStyle(LK_CSharp)`, so Microsoft formatting is the default baseline.
- Local static `format(...)` overloads: support explicit `(Offset, Length)` range formatting and direct `FormatStyle` use within this file.
- `getStyleWithColumns(unsigned)`: convenience for C# Microsoft style with custom `ColumnLimit`.

Coverage themes visible in tests:
- Core declarations: classes, interfaces, enums, access modifiers, constructors, namespace indentation.
- Strings: normal, verbatim (`@"..."`), interpolated (`$"..."`, `$@"..."`, `@$"..."`), multiline verbatim strings, escaped quotes, string breaking under `BreakStringLiterals`.
- Modern C# operators/syntax: fat arrows, null-conditional `?.`, null-coalescing `??`, null-coalescing assignment `??=`, null-forgiving `!`, default literal, switch expressions, tuple returns, tuple deconstruction/patterns, nullable types.
- Attributes and parameter attributes, including adjacency/wrapping behavior.
- Lambdas/object initializers/array initializers/named arguments/property accessors, including expression-bodied accessors.
- Style toggles: `BreakBeforeBraces`, `SpaceBeforeParens`, `SpaceAfterCStyleCast`, `SpaceBeforeAssignmentOperators`, `AlignOperands`, `AllowShortBlocksOnASingleLine`, `AllowShortFunctionsOnASingleLine`, `NamespaceIndentation`, `BraceWrapping.AfterEnum/AfterClass`, `BreakAfterReturnType`, `IndentWidth`, `ColumnLimit`.
- Incomplete/crasher coverage: `verifyIncompleteFormat(...)`, `verifyNoCrash`, `EXPECT_NE("", format("int where b <"))`.

Dependencies:
- Inherits the generic test harness from `FormatTestBase.h`.
- Relies on `clang::format` style factories: `getMicrosoftStyle`, `getGoogleStyle`, `getLLVMStyle`.
- Uses core formatter APIs via the helper `format` overloads.

Integration role:
- Acts as executable specification for C# support in clang-format. Many tests encode prior bugs or unsupported corners through comments, especially around interpolated/verbatim strings, lambdas, and attribute parsing.
- Confirms that generic style machinery (`FormatStyle`) behaves correctly when interpreted in the C# lexer/parser pipeline.

Risks:
- Several comments note known limitations rather than full support, especially around certain verbatim-string lexer cases and multiline literal handling in `verifyFormat`.
- This file is large and highly example-driven; semantic intent often lives only in test names/comments, so regressions can be hard to localize without understanding the exact syntax family being exercised.
- Some tests assert incomplete formatting or non-empty output rather than exact formatting, which catches crashes/parser failures but leaves output quality less constrained.

Study notes:
- Good entry points for C# formatter behavior are `Attributes`, `CSharpLambdas`, `CSharpPropertyAccessors`, and `CSharpSpaces`; together they cover most parser-sensitive branches.
- Microsoft vs Google vs LLVM style differences are intentionally mixed; do not assume one canonical C# style across the file.
- Partial-range formatting appears in the generic helper but is rarely used here; most tests validate whole-snippet normalization and stability.
