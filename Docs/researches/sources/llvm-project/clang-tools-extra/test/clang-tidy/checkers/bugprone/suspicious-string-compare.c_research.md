# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-string-compare.c

## Purpose
This C fixture tests `bugprone-suspicious-string-compare` for `strcmp`, warning when comparison results are used as booleans, negated incorrectly, compared to suspicious constants, or implicitly cast through suspicious floating comparison.

## Important APIs/Data Structures
The file declares `static const char A[] = "abc"` and `int strcmp(const char *, const char *)`.

## Control Flow
`test_warning_patterns` covers raw `if (strcmp(...))`, logical-or with a raw comparison, comparisons to `1`, `-1`, `'0'`, and `0.`, plus `!strcmp`. `test_structure_patterns` covers `if`, `while`, and `for` conditions. Valid wrappers return, assign, or select `strcmp` results without forcing diagnostics.

## Dependencies
The fixture depends on `%check_clang_tidy`, C parsing, local prototypes, and FileCheck comments.

## Integration Points
It validates global C function matching, result-use classification, implicit boolean conversion warnings, and logical-not warnings outside C++ member-call syntax.

## Risks
The checker must respect the convention that zero means equality. False positives around explicit `< 0` or `> 0` ordering checks would be disruptive.

## Test/Build Signals
Passing means suspicious C uses of compare results warn while conventional explicit-zero comparisons remain accepted.
