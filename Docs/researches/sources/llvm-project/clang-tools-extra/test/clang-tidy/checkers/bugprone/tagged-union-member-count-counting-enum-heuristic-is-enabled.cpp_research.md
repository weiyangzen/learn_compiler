# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-heuristic-is-enabled.cpp

## Purpose
This fixture verifies `bugprone-tagged-union-member-count` when the counting-enum heuristic is enabled.

## Important APIs/Data Structures
It defines prefix and suffix cases such as `IncorrectBecauseHeuristicIsEnabledPrefixCase`, `IncorrectBecauseHeuristicIsEnabledSuffixCase`, `CountingEnumCaseInsensitivityTest1/2`, alias cases, `TagWhereCounterIsTheSmallest`, and `TagWhereCounterLikeNameIsNotLast`.

## Control Flow
The file is declaration driven. Expected warnings show that final `last*` or `*_count` enumerators are discounted, matching is case-insensitive, aliases affect unique tag counting, and only the last enum constant can be a counting enum.

## Dependencies
The RUN line configures the checker with the counting-enum heuristic enabled and uses tagged-union test input headers as needed.

## Integration Points
It validates count/sentinel enumerator recognition and how that feeds member-count comparison.

## Risks
The heuristic can misclassify real union alternatives as count sentinels or fail to recognize common `Count`/`Last` naming patterns.

## Test/Build Signals
Passing means diagnostics reflect heuristic-adjusted tag counts.
