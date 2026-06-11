# Research: sources/llvm-project/clang/unittests/Format/FormatTestTableGen.cpp

Source group: `group-006121-100ad9043a59`
Grouped report: `Docs/researches/groups/group-006121-100ad9043a59_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestTableGen.cpp`
- Purpose: regression suite for `FormatStyle::LK_TableGen`, covering TableGen syntax-specific wrapping, alignment, and DAG argument formatting.
- Important symbols: static helpers `format(...)` and overloaded `verifyFormat(...)` run full-range formatting, stability checks, and “messed up input” normalization through `test::messUp`.
- Configuration under test: uses `getGoogleStyle(FormatStyle::LK_TableGen)` with a low `ColumnLimit`, then exercises TableGen-specific knobs such as `TableGenBreakInsideDAGArg`, `TableGenBreakingDAGArgOperators`, `AlignConsecutiveTableGenBreakingDAGArgColons`, `AlignConsecutiveTableGenCondOperatorColons`, and `AlignConsecutiveTableGenDefinitionColons`.
- Dependencies: `FormatTestUtils.h`, `clang/Format/Format.h`, LLVM debug support, and `gtest`.
- Integration role: covers language-specific tokenization/formatting for `.td` files, including bang operators, DAG args, paste operator, `def`/`class`/`multiclass`/`defm`/`foreach` constructs, multiline code literals, and alignment features that do not exist in C++.
- Risks and study notes: `test::messUp` does not understand multiline TableGen code literals, so some tests bypass the normal stability helper. The file is a good map of TableGen-specific `FormatStyle` extensions and where syntax-sensitive line breaking is expected.
