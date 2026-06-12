# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/android/comparison-in-temp-failure-retry.c

## Purpose
Tests `android-comparison-in-temp-failure-retry`, warning when comparisons are placed inside `TEMP_FAILURE_RETRY` instead of around the retrying call.

## Important APIs/Data Structures
Defines Android-style `TEMP_FAILURE_RETRY`, errno-related constants or declarations, and C expressions using comparisons around retryable calls. Key macros include `#define TEMP_FAILURE_RETRY(x)                                                  \`, `#define INDIRECT TEMP_FAILURE_RETRY`, `#define TFR(x) TEMP_FAILURE_RETRY(x)`, `#define ADD_TFR(x) (1 + TEMP_FAILURE_RETRY(x) + 1)`, ... Representative declarations: `int foo(void);`; `int bar(int a);`; `void test(void) {`; `int i;`; `void control_flow(void) {`.

## Control Flow
The file contrasts bad macro arguments containing comparisons with acceptable patterns where the comparison is outside the macro or the macro argument is a plain call/expression. The source has 148 lines, 25 CHECK directives, and 25 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained C `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s android-comparison-in-temp-failure-retry %t`

## Integration Points
Validates an Android portability checker focused on EINTR retry macro misuse. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Macro argument source ranges are fragile; the checker must identify the comparison inside the macro invocation without warning on unrelated comparisons.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 25 total CHECK lines.
