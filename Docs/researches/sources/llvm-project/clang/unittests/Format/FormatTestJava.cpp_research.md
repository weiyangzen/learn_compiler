# Research: sources/llvm-project/clang/unittests/Format/FormatTestJava.cpp

Source group: `group-006120-8904c27df671`
Grouped report: `Docs/researches/groups/group-006120-8904c27df671_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestJava.cpp`
- Purpose: Java-specific formatter regression suite validating `LK_Java` behavior across declarations, annotations, generics, enums, lambdas, method references, switch expressions, text blocks, and Java brace/spacing options.
- Important symbols/configuration: `FormatTestJava` inherits `test::FormatTestBase`, overrides `getDefaultStyle()` to return `getGoogleStyle(FormatStyle::LK_Java)`, and provides `getStyleWithColumns(...)`. Tests adjust `BreakBeforeBinaryOperators`, `Cpp11BracedListStyle`, `BreakBeforeBraces`, `BraceWrapping`, `AlignConsecutiveDeclarations`, `SpacesInSquareBrackets`, `AllowShortCaseExpressionOnASingleLine`, `IndentCaseLabels`, and `AlignConsecutiveShortCaseStatements`.
- Dependencies: `FormatTestBase.h` provides shared helpers like `verifyFormat`, `verifyNoChange`, and likely `format`. The suite depends on `FormatStyle` presets (`Google`, `Chromium`, `LLVM`) to verify style-specific Java behavior.
- Integration role: this is the contract for Java tokenization and wrapping decisions, including Java-only constructs such as `instanceof` wrapping, annotations on declarations/parameters, wildcard generics, multi-catch, try-with-resources, method references (`::`), modern switch expressions with `->`/`yield`, text blocks (`"""`), and `record` formatting.
- Risks: modern Java syntax support is configuration-heavy and can regress when shared C++/Java formatter logic changes. Switch-expression alignment and text block preservation are especially brittle because they mix new syntax with whitespace-preservation rules. Some tests also ensure C++ keyword overlap does not misclassify Java identifiers.
- Study notes: high-signal clusters are `ClassDeclarations`, `Annotations`, `Generics`, `MethodReference`, `SwitchExpression`, `ShortCaseExpression`, `TextBlock`, and `BreakAfterRecord`; they show where Java diverges from the common formatter core.
