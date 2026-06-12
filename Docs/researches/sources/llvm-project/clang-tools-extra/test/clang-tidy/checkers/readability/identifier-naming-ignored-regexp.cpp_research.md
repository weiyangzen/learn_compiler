# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-ignored-regexp.cpp

## Purpose
This test verifies per-kind ignored regular expressions in `readability-identifier-naming`. It confirms that selected parameter, class, and struct names bypass case-style diagnostics while non-matching names are still checked.

## Important APIs/Data Structures
Fixtures include overloaded `testFunc` declarations with short parameter names, classes `fo`, `fofo`, `foo`, `fooo`, `afooo`, and struct `soo`. The configuration sets `ParameterIgnoredRegexp`, `ClassIgnoredRegexp`, and `StructIgnoredRegexp`.

## Control Flow
There is no runtime control flow. The checker processes declarations, tests the appropriate ignored regex for the identifier kind, and either suppresses or emits case-style diagnostics.

## Dependencies
The file depends on `%check_clang_tidy` and inline configuration. The struct ignored regex intentionally contains `$invalidregex[` after valid alternatives, probing robustness around invalid regex text.

## Integration Points
It integrates option parsing, regex compilation, and the identifier-naming check's per-kind suppression path.

## Risks
Regex anchoring and invalid-regex handling are the primary risks. A change in regex engine behavior could either over-suppress names such as `afooo` or stop suppressing intended short names.

## Test/Build Signals
The `RUN:` command executes the checker. Expected diagnostics for non-ignored parameters/classes and no diagnostics for ignored forms are the signal.
