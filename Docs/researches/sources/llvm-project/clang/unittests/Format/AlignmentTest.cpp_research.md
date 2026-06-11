# Research: sources/llvm-project/clang/unittests/Format/AlignmentTest.cpp

Source group: `group-006117-7d7f24fa8df5`
Grouped report: `Docs/researches/groups/group-006117-7d7f24fa8df5_research.md`

## `sources/llvm-project/clang/unittests/Format/AlignmentTest.cpp`
Purpose: exhaustive unit coverage for clang-format alignment behavior. `AlignmentTest` derives from `test::FormatTestBase` and uses `verifyFormat`, `verifyNoChange`, `format`, and `EXPECT_EQ` to assert formatting outcomes for many `FormatStyle` combinations.

Important symbols/configuration: the file mainly exercises `FormatStyle` knobs around `AlignConsecutiveMacros`, `AlignConsecutiveAssignments`, `AlignConsecutiveDeclarations`, `AlignConsecutiveBitFields`, `AlignConsecutiveShortCaseStatements`, `AlignArrayOfStructures`, `AlignEscapedNewlines`, `BreakBeforeBinaryOperators`, `PointerAlignment`, `BitFieldColonSpacing`, `UseTab`, `ColumnLimit`, `PackArguments`, `PackParameters`, `BraceWrapping`, `AlignOperands`, `SpacesInAngles`, and `SpacesInParens`. Test groups are organized by feature area: macros, assignments, declarations, enum assignments, compound assignments, bitfields, short `case` labels, line-broken initializers, initializer designated fields, array-of-structures left/right alignment, non-square arrays, preprocessor `#else` alignment, and continued/tab-aligned wrapping.

Dependencies/integration role: depends on `FormatTestBase.h` and therefore the formatter test harness plus GoogleTest macros. Integration-wise this is a regression suite for formatter token alignment logic across C/C++ syntax, comments, macros, braced initializers, lambdas, designated initializers, and preprocessor structure.

Risks: this file shows many historically fragile areas: comments and empty lines splitting alignment groups, escaped newline alignment interacting with macro bodies, nested lambdas/braced initializers moving continuation indentation, array-of-structures crashing or misaligning on non-square input, and known disabled/`FIXME` cases documenting unresolved bugs or unstable behavior. Several tests explicitly guard prior LLVM/GitHub issues.

Study notes: read by feature cluster, not top-to-bottom. The most informative tests are the ones that toggle one field at a time on the same input, because they reveal the formatter’s grouping boundaries and precedence rules. The non-crash tests are especially useful for understanding parser/annotator edge cases beyond pure whitespace policy.
