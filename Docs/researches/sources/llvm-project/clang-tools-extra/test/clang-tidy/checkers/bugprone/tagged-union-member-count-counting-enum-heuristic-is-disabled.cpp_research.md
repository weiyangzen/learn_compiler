# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-heuristic-is-disabled.cpp

## Purpose
This fixture verifies `bugprone-tagged-union-member-count` behavior when the counting-enum heuristic is disabled.

## Important APIs/Data Structures
The file defines `IncorrectBecauseHeuristicIsDisabledPrefixCase`, `CorrectBecauseHeuristicIsDisabledPrefixCase`, `IncorrectBecauseHeuristicIsDisabledSuffixCase`, and `CorrectBecauseHeuristicIsDisabledSuffixCase`, using `lasttag`, `lasttags`, and `tags_count` enumerators.

## Control Flow
Declarations are arranged so `last*` and `*_count` enumerators still count as real tags. Three-member unions paired with four tags warn as "fewer data members"; four-member unions do not warn.

## Dependencies
The RUN line configures the checker with the counting-enum heuristic disabled and may include the tagged-union input headers.

## Integration Points
It validates option-controlled enum-member counting and tagged-union candidate detection.

## Risks
A disabled heuristic should not still strip count/sentinel enumerators. Otherwise diagnostics would be inconsistent with user configuration.

## Test/Build Signals
Passing means warning counts reflect raw enum enumerator counts with the heuristic disabled.
